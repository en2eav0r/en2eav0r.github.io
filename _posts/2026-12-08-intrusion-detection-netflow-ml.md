---
title: "Detecting Cyber Intrusions with Machine Learning: Port Scans in Real Network Traffic"
description: "An intrusion detection project from A to Z on the SIMARGL2021 dataset: cleaning real network flows, training three classifiers, reading every output, and testing them on an attack they had never seen."
date: 2026-12-08 00:00:00 +0000
categories: [Projects]
tags: [intrusion-detection, machine-learning, netflow, python, scikit-learn, random-forest, nids, cybersecurity]
image:
  path: /assets/images/intrusion-detection/confusion-random-forest.png
  alt: Confusion matrix of the Random Forest on NULL scans, XMAS scans and normal traffic
---

I wanted a machine learning project on my own ground, network security, right after finishing a supervised learning course. The idea comes from Educative's guided project *Detect Cyber Intrusion Using Machine Learning*: take real network traffic, train three classifiers to separate attacks from normal flows, and compare them. I wrote my own code and pushed the analysis further than the original plan, because the first results looked too good to trust.

This post walks through all of it, step by step: what the data is, why each preprocessing choice was made, what every step prints, and what the models really learned. That last part surprised me most.

## The data: SIMARGL2021

The dataset comes from RoEduNet, the Romanian education and research network, as part of the European SIMARGL project. The team captured real traffic on an academic network, ran attacks against it, and labelled every flow. It is described in Mihailescu et al., *The Proposition and Evaluation of the RoEduNet-SIMARGL2021 Network Intrusion Detection Dataset*, Sensors 21(13): 4319 (2021), and published on [Kaggle](https://www.kaggle.com/datasets/h2020simargl/simargl2021-network-intrusion-detection-dataset) under CC BY 4.0.

The data is in NetFlow v9 format. If you have never worked with it: a router or probe does not keep every packet. It summarises each conversation (a "flow") into one line with the source and destination ports, the protocol, how many bytes and packets went each way, the TCP flags seen, the duration, and so on. Here the probe was nProbe, which also guesses the application protocol (DNS, TLS, HTTP...) with deep packet inspection.

The full dataset is four CSV files, about 10.5 GB. I used the smallest one, `dataset-part3.csv`: 343 MB once unzipped, 1,330,692 flows and 50 columns. Its `LABEL` column has three values:

| Class | Flows | Share |
|---|---|---|
| Normal flow | 1,315,037 | 98.8% |
| NULL Scan | 8,497 | 0.6% |
| XMAS Scan | 7,158 | 0.5% |

Both attacks are port scans, the reconnaissance step before an intrusion. A NULL scan sends TCP packets with no flag at all. A XMAS scan sends packets with FIN, PSH and URG set together, "lit up like a Christmas tree". Neither is a normal TCP opening, and the standard says a closed port must answer such packets with a reset while an open port stays silent. That difference lets an attacker map open ports, sometimes past simple firewalls that only watch for SYN packets. In nmap, these are `-sN` and `-sX`.

The other files contain SYN scans and denial of service attacks (Slowloris, R-U-Dead-Yet). I come back to that at the end.

## Step 1: load a sample

```python
raw = pd.read_csv("data/dataset-part3.csv")
df = raw.sample(n=300_000, random_state=42).reset_index(drop=True)
```

```text
Fichier complet : (1330692, 50)
Échantillon : (300000, 50)
```

(The notebook prints are in French, I left them as they are.)

300,000 flows is enough to train on and keeps every model under a few seconds on a laptop. `random_state=42` makes the sample, and everything after it, reproducible.

## Step 2: remove what would let the model cheat

This is the step where most of the thinking goes. A column can be perfectly predictive and still be useless, or worse.

```python
id_and_time_columns = [
    "FLOW_ID", "TOTAL_FLOWS_EXP",
    "IPV4_SRC_ADDR", "IPV4_DST_ADDR",
    "FIRST_SWITCHED", "LAST_SWITCHED",
    "FLOW_START_SEC", "FLOW_START_MILLISECONDS",
    "FLOW_END_SEC", "FLOW_END_MILLISECONDS",
    "SRC_TO_DST_SECOND_BYTES", "DST_TO_SRC_SECOND_BYTES",
    "PROTOCOL",
]
df = df.drop(columns=id_and_time_columns)
```

Here is why each group goes:

- `FLOW_ID` is a counter. `TOTAL_FLOWS_EXP` turned out to be equal to `FLOW_ID` on every row. Neither says anything about behaviour.
- The IP addresses are the big one. In this file, every scan comes from a single machine. Keep the source IP and the model learns "this address is the attacker", gets a perfect score, and is useless the day the scan comes from somewhere else.
- The timestamps have the same problem. The attacks were run at specific times, so a model could learn the clock instead of the attack.
- `SRC_TO_DST_SECOND_BYTES` and `DST_TO_SRC_SECOND_BYTES` are read as text by pandas. Opening them shows why: they hold lists of bytes per second, like `"40,52,..."`. That information is already summed up in `IN_BYTES` and `OUT_BYTES`.
- `PROTOCOL` is the protocol number (6, 17, 1) and duplicates `PROTOCOL_MAP` (tcp, udp, icmp).

Then the columns with a single value, and the duplicate rows:

```python
constant_columns = [col for col in df.columns if df[col].nunique() <= 1]
df = df.drop(columns=constant_columns)
df = df.drop_duplicates().dropna()
```

```text
Colonnes constantes supprimées : ['BIFLOW_DIRECTION', 'FIREWALL_EVENT', 'FLOW_ACTIVE_TIMEOUT', 'FLOW_INACTIVE_TIMEOUT', 'FRAME_LENGTH', 'MAX_IP_PKT_LEN', 'MIN_IP_PKT_LEN', 'SAMPLING_INTERVAL']
Doublons et lignes incomplètes supprimés : 23427
Après nettoyage : (276573, 29)
```

Eight columns never change in this file, so they carry no information. The 23,427 removed rows are exact duplicates: once the IDs and timestamps are gone, many short DNS lookups become identical lines. There were no missing values. We are left with 276,573 flows and 29 columns, including the label.

## Step 3: explore

```text
LABEL
Normal flow    273108
NULL Scan        1844
XMAS Scan        1621

Normal flow    98.75 %
NULL Scan       0.67 %
XMAS Scan       0.59 %
```

<img src="/assets/images/intrusion-detection/class-distribution.png" alt="Bar chart of flows per class on a log scale" />
<small class="media-caption">Normal traffic dwarfs both scans. The y axis is logarithmic, otherwise the two attack bars would be invisible.</small>

This is the most important number of the project. A model that answers "normal" every time is already right 98.75% of the time while detecting nothing. So accuracy, the default metric, will tell us almost nothing. I will judge the models on precision, recall and F1 for each class, and on the macro average, which gives each class the same weight whatever its size.

A quick look at the median flow of each class already shows the scans' shape:

| | IN_PKTS | OUT_PKTS | IN_BYTES | OUT_BYTES | Duration (ms) | TCP_FLAGS |
|---|---|---|---|---|---|---|
| NULL Scan | 1 | 1 | 44 | 40 | 1 | 22 |
| Normal flow | 1 | 1 | 90 | 141 | 27 | 2 |
| XMAS Scan | 1 | 1 | 44 | 40 | 1 | 22 |

A scan flow is one tiny packet each way, over in a millisecond. Notice too that the two scans have exactly the same medians. Keep that in mind.

Two columns are text: `PROTOCOL_MAP` and `L7_PROTO_NAME` (the application protocol guessed by the probe). The other 26 are numbers.

## Step 4: prepare the encoding and scaling

```python
preprocessor = ColumnTransformer(transformers=[
    ("num", StandardScaler(), numerical_features),
    ("cat", OneHotEncoder(handle_unknown="infrequent_if_exist",
                          min_frequency=50, sparse_output=False),
     categorical_features),
])

label_encoder = LabelEncoder()
y = label_encoder.fit_transform(df["LABEL"])
```

```text
{'NULL Scan': 0, 'Normal flow': 1, 'XMAS Scan': 2}
```

Models only take numbers. One-hot encoding turns each text value into its own 0/1 column: `PROTOCOL_MAP = tcp` becomes `PROTOCOL_MAP_tcp = 1`. `L7_PROTO_NAME` has more than 200 different values, most of them rare, so `min_frequency=50` groups every value seen fewer than 50 times into a single "infrequent" column. Without it, we would get hundreds of nearly empty columns.

`StandardScaler` rescales each number column to a mean of 0 and a standard deviation of 1, so that byte counts in the millions do not dominate flags worth 0 or 1. I will be honest about this one: none of the three models in this project actually needs it. Trees split on thresholds, and Gaussian Naive Bayes models each column separately. I kept it because the original plan has it, and because it becomes necessary the day you add a logistic regression, an SVM or a KNN.

The original plan standardises the data *before* splitting it into train and test sets. I changed that. If the scaler computes its mean and standard deviation on all the data, the test set leaks into the training. That is why nothing is fitted at this step: the `ColumnTransformer` is only defined here, and it learns its parameters on the training set in the next step.

## Step 5: split into train and test

```python
X = df.drop(columns="LABEL")
X_train_raw, X_test_raw, y_train, y_test = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=42
)
X_train = preprocessor.fit_transform(X_train_raw)   # fit on train only
X_test = preprocessor.transform(X_test_raw)         # transform only
```

```text
Train : (221258, 124) Test : (55315, 124)
Attaques dans le test : {'NULL Scan': 369, 'Normal flow': 54622, 'XMAS Scan': 324}
```

The 29 columns became 124 after one-hot encoding. `stratify=y` keeps the same class proportions in both sets. With attacks this rare, a random split without it could leave the test set with too few scans to measure anything. Here the test set has 369 NULL scans and 324 XMAS scans to catch among 54,622 normal flows.

## Steps 6 to 11: three models

All three are trained the same way, with the training time measured:

```python
start = time.perf_counter()
model.fit(X_train, y_train)
training_time = time.perf_counter() - start
```

I picked nothing exotic. Each model stands for a different way of thinking:

- a decision tree asks yes/no questions on the columns, one after the other, which a human can read;
- a Random Forest trains 100 trees on random parts of the data and lets them vote, which is usually more stable than one tree;
- Gaussian Naive Bayes assumes each column follows a bell curve within each class, independently of the others, and picks the most probable class. It is very fast and very simplistic.

### Random Forest

```text
Random Forest : accuracy = 0.9987, entraînement = 5.95 s
              precision    recall  f1-score   support

   NULL Scan     0.9030    0.9079    0.9054       369
 Normal flow     0.9999    0.9999    0.9999     54622
   XMAS Scan     0.9057    0.8889    0.8972       324

    accuracy                         0.9987     55315
   macro avg     0.9362    0.9322    0.9342     55315
```

How to read it: precision answers "when the model says NULL scan, how often is it right?" (90%). Recall answers "of the real NULL scans, how many did it find?" (91%). F1 combines the two. The macro average F1 is 0.934, far below the 0.9987 accuracy, and much more honest.

The confusion matrix shows where the errors are. Rows are the truth, columns the prediction:

<img src="/assets/images/intrusion-detection/confusion-random-forest.png" alt="Random Forest confusion matrix" />
<small class="media-caption">Most errors sit in the corners: 27 NULL scans called XMAS, 35 XMAS scans called NULL. Only 8 scans pass as normal traffic, and only 4 normal flows trigger a false alarm.</small>

This changes the story. Of the 72 attacks the forest gets wrong, 62 are scans mistaken for the *other* scan. If the question is simply "is this a scan or not?", the model misses 8 out of 693 and raises 4 false alarms out of 54,622 normal flows.

### Decision tree

```text
Temps d'entraînement : 1.85 s, profondeur : 32

   NULL Scan     0.9258    0.9133    0.9195       369
 Normal flow     0.9999    0.9999    0.9999     54622
   XMAS Scan     0.9018    0.9074    0.9046       324
   macro avg     0.9425    0.9402    0.9413     55315
```

Slightly better than the forest here, three times faster to train. Its first rules are readable with `export_text`:

```text
|--- cat__L7_PROTO_NAME_TLS <= 0.50
|   |--- cat__L7_PROTO_NAME_ICMP <= 0.50
|   |   |--- cat__L7_PROTO_NAME_HTTP <= 0.50
|   |   |   |--- class: 1
...
|--- cat__L7_PROTO_NAME_TLS >  0.50
|   |--- num__TCP_WIN_MIN_OUT <= -0.42
...
```

The first question the tree asks is "did the probe label this flow TLS?". Remember this. Also, the thresholds are on standardised values (-0.42 means "0.42 standard deviations below the mean"), which no analyst can read directly. If I wanted rules for a SOC, I would train the tree on the raw values, since a tree does not need scaling anyway.

### Naive Bayes

```text
Naive Bayes : accuracy = 0.9913, entraînement = 0.41 s

   NULL Scan     0.3831    0.1599    0.2256       369
 Normal flow     1.0000    0.9969    0.9985     54622
   XMAS Scan     0.4526    0.9877    0.6208       324
   macro avg     0.6119    0.7148    0.6149     55315
```

<img src="/assets/images/intrusion-detection/confusion-naive-bayes.png" alt="Naive Bayes confusion matrix" />
<small class="media-caption">Naive Bayes calls almost every scan XMAS, and flags 168 normal flows as attacks.</small>

At 99.1% accuracy it looks fine, and it is the worst model by far. The matrix is more nuanced than the report, though. It does not let a single scan through as normal traffic. Its problems are elsewhere: it labels 310 of the 369 NULL scans as XMAS, and it raises 168 false alarms on normal traffic, forty times more than the forest. In a SOC, that is the kind of noise that makes analysts stop reading alerts. The cause is its assumption: byte and packet counts are very skewed and strongly linked to each other, the opposite of independent bell curves.

## Step 12: compare

```text
                   accuracy  F1 macro  rappel macro  entraînement (s)
Random Forest        0.9987    0.9342        0.9322            5.9515
Arbre de décision    0.9988    0.9413        0.9402            1.8466
Naive Bayes          0.9913    0.6149        0.7148            0.4131
```

<img src="/assets/images/intrusion-detection/model-comparison.png" alt="Scores and training times of the three models" />
<small class="media-caption">On accuracy (blue), the three models look the same. Macro F1 (orange) separates them. Training times move by a few tenths of a second from one run to the next.</small>

The tree and the forest are tied, the tree is faster. For a real IDS I would still lean towards the forest. A single tree 32 levels deep can change a lot if the data shifts a little, while 100 trees voting are more stable, and six seconds of training is nothing. That is where Educative's plan ends. I had three more questions.

## Going further 1: is 99% even good?

```python
dummy = DummyClassifier(strategy="most_frequent").fit(X_train, y_train)
```

```text
Accuracy : 0.9875
F1 macro : 0.3312
Rappel macro : 0.3333
```

A "model" that always answers "normal" gets 98.75% accuracy. That settles the accuracy question for good on this data. The real gap between the forest and doing nothing is 0.93 against 0.33 in macro F1.

## Going further 2: was the test split lucky?

One split can land on an easy test set by chance. A 5-fold stratified cross-validation trains and tests the forest five times on different parts of the data:

```python
cv_pipeline = Pipeline([("preprocessing", preprocessor), ("model", RandomForestClassifier(...))])
cross_validate(cv_pipeline, X, y,
               cv=StratifiedKFold(n_splits=5, shuffle=True, random_state=42),
               scoring=("f1_macro", "recall_macro"))
```

```text
f1_macro : moyenne 0.9444, écart-type 0.0056, folds [0.9517 0.9421 0.9371 0.9411 0.9501]
recall_macro : moyenne 0.9454, écart-type 0.0055, folds [0.953  0.9449 0.9374 0.9418 0.9498]
```

The score holds, with a spread of half a point between folds. The preprocessing sits inside the `Pipeline` so that each fold fits its own scaler and encoder on its own training part. Otherwise the leak from step 4 would come back through the side door.

## Going further 3: what did the model actually learn?

This is the question I care most about for a security tool. I expected `TCP_FLAGS` at the top, since the whole difference between a NULL and a XMAS scan is in the flags.

<img src="/assets/images/intrusion-detection/feature-importance.png" alt="Top 15 features of the Random Forest" />
<small class="media-caption">The forest relies first on the source port and the TLS label. TCP_FLAGS comes thirteenth.</small>

Permutation importance tells the same story. It shuffles one column at a time on the test set and measures how much the macro F1 drops:

```text
cat__L7_PROTO_NAME_TLS             0.5319
num__L4_SRC_PORT                   0.2910
num__TCP_WIN_MSS_IN                0.2388
num__FLOW_DURATION_MICROSECONDS    0.0415
...
num__TCP_FLAGS                     0.0056
```

So I looked at the scans directly:

| | Destination port | TCP_FLAGS | TCP MSS | App protocol |
|---|---|---|---|---|
| NULL Scan | 443 (1,815 of 1,844) | 22 (1,810) | 1460 (1,815) | TLS (1,815) |
| XMAS Scan | 443 (1,594 of 1,621) | 22 (1,589) | 1460 (1,594) | TLS (1,594) |

In this file, both scans target port 443, the probe labels them TLS, and `TCP_FLAGS` is 22 for both. 22 means SYN, RST and ACK. A NULL scan sends no flag at all, and a XMAS scan sends neither SYN nor ACK. So the value stored by the probe does not reflect the scanner's packets alone, and it cannot tell the two attacks apart.

That explains everything above. The model separates scans from normal traffic very well, mostly because a one-packet "TLS" flow to port 443 with this exact TCP profile looks nothing like real browsing. It cannot separate NULL from XMAS because, at the NetFlow level, there is almost nothing left to separate. No algorithm will fix that. The information is not in the data.

It also sets the limit of the whole project. The model recognises these scans, from this machine, on this network, as seen by this probe. A NULL scan on port 22 from another host might look completely different. The weight of `L4_SRC_PORT` bothered me too. It could be a habit of the scanning tool rather than a real sign of a scan. So I tested it.

## Going further 4: does it catch a scan it has never seen?

Everything so far tests the model on attacks it already knows. Train and test sets are random slices of the same morning, so the test scans come from the same runs as the training scans. A real IDS meets attacks it was never trained on.

The file makes an honest test possible, because the two attacks did not happen at the same time on 28 May 2021 (UTC):

| Traffic | When |
|---|---|
| XMAS Scan | 05:00 to 07:00 |
| NULL Scan | 08:00 to 10:00 |
| Normal flow | 04:00 to 11:00, all along |

This is also a nice proof that dropping the timestamps in step 2 was right: with the clock, the model could have told the two scans apart without learning anything about scans.

I cut the file at 07:30 and asked a simpler question, "attack or normal?". Test A trains on the early part, which only has XMAS scans, and tests on the late part, which only has NULL scans. Test B does the opposite. Either way, the attack in the test set is one the model has never seen. Constant columns and the preprocessing are computed on the training period only.

```python
df["time"] = pd.to_datetime(df["FLOW_START_SEC"], unit="s")
cut = pd.Timestamp("2021-05-28 07:30:00")
period_early = df[df["time"] < cut]    # normal + XMAS
period_late = df[df["time"] >= cut]    # normal + NULL

y_train = (train_df["LABEL"] != "Normal flow").astype(int)   # 1 = any attack
```

```text
4 h - 7 h 30 (430741, 37) {'Normal flow': 423668, 'XMAS Scan': 7073}
7 h 30 - 11 h (786727, 37) {'Normal flow': 778409, 'NULL Scan': 8318}
```

This time I used the whole file, not a sample.

| Test | Model | Attacks caught | False alarms |
|---|---|---|---|
| A: learned XMAS, tested on NULL | Random Forest | 6,643 of 8,318 (79.9%) | 4 |
| | Decision Tree | 8,206 of 8,318 (98.7%) | 9 |
| | Naive Bayes | 8,274 of 8,318 (99.5%) | 1,247 |
| B: learned NULL, tested on XMAS | Random Forest | 7,042 of 7,073 (99.6%) | 127 |
| | Decision Tree | 7,042 of 7,073 (99.6%) | 133 |
| | Naive Bayes | 7,073 of 7,073 (100%) | 1,955 |

Test B goes well. Test A is strange. The best model of the project misses one NULL scan in five, although we just saw that NULL and XMAS scans look the same in NetFlow. Only one column really differs between them: the source port.

<img src="/assets/images/intrusion-detection/scanner-source-ports.png" alt="Histogram of scanner source ports during the XMAS and NULL periods" />
<small class="media-caption">Source ports picked by the scanning tool. They come in tight clusters, probably one per run of the tool. During the XMAS period it never went above 51,712. During the NULL period, 29% of flows used a higher port.</small>

When a machine opens a connection, its own port is picked more or less at random. It says nothing about whether the connection is an attack. But in the training period, every scan happened to use a source port below 51,712, so the forest learned something like "a scan has a source port under 51,712". True in its data, and meaningless. When the tool moved to higher ports, the forest stopped seeing the scans.

The proof is simple: drop `L4_SRC_PORT` and run both tests again.

| Test | Random Forest with source port | Random Forest without source port |
|---|---|---|
| A: learned XMAS, tested on NULL | 6,643 of 8,318 (79.9%), 4 false alarms | 8,216 of 8,318 (98.8%), 4 false alarms |
| B: learned NULL, tested on XMAS | 7,042 of 7,073 (99.6%), 127 false alarms | 7,043 of 7,073 (99.6%), 126 false alarms |

Without the source port, the forest catches 98.8% of a scan type it has never seen, still with only 4 false alarms on 778,409 normal flows. Removing a column made the model better. That only shows up when you test on something new: in the random split of the earlier steps, the shortcut worked perfectly, because train and test scans came from the same runs of the tool.

Two more things show up in this table. Naive Bayes catches nearly everything, at the price of 1,247 to 1,955 false alarms, which confirms it is not usable. And test B has more false alarms than test A, around 130 instead of 4. The model is tested on early morning traffic it never saw, and some of those normal flows look unusual to it. Normal traffic changes over a day too.

I want to be honest about the limit of this test. Generalising from XMAS to NULL is the easy case, since both leave the same trace in NetFlow. It does not tell whether the model would catch a SYN scan or a denial of service. That needs another file of the dataset.

## What I take from it

The project as planned is short. The interesting part came after, when I stopped trusting the 99.9%.

On imbalanced security data, accuracy says nothing. A detector that sees no attack at all scores 98.75%. Macro F1 and the confusion matrix are what show the real behaviour.

A good score is not a working detector either. Before I believe a model, I want to know what it relies on. Here, dropping the IP addresses and timestamps was obvious. The source port was not. It looked like a harmless network field, it sat at the top of the importance chart, and the random test split gave no sign of trouble. Only a test on an attack the model had never seen exposed it, and dropping it took the detection of that unseen attack from 80% to 99%.

So my rule from now on: a random split tells you whether the model learned the training data, and a split by time or by attack tells you whether it learned the attack. For a security tool, only the second one matters.

If I take this further, I would test the model on the other files of the dataset, which hold SYN scans and denial of service attacks, to see whether it catches attacks that really look different. And I would merge NULL and XMAS into one "scan" class, since that is the question an analyst actually asks.

The dataset is free on [Kaggle](https://www.kaggle.com/datasets/h2020simargl/simargl2021-network-intrusion-detection-dataset). If you want a guided version of the basic project, the original is on [Educative](https://www.educative.io/courses/fundamentals-of-machine-learning-a-pythonic-introduction/qZGmn7AR3nD/project).

*Dataset: M.-E. Mihailescu, D. Mihai, M. Carabas, M. Komisarek, M. Pawlicki, W. Holubowicz, R. Kozik, "The Proposition and Evaluation of the RoEduNet-SIMARGL2021 Network Intrusion Detection Dataset", Sensors 21(13): 4319, 2021. CC BY 4.0.*
