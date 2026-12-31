# ML-project

# UPIShield AI — UPI Fraud Detection

UPIShield AI is a machine learning project that aims to flag suspicious Unified Payments Interface (UPI) transactions for review. The main question is whether a model can catch more simulated fraud cases without raising too many false alarms.

**Status** — Planning stage. The first milestone is a synthetic CSV dataset. Training and evaluation are pending.

## What the model will learn

Imagine a sender who usually transfers ₹400. At 2 AM, they send ₹25,000 to a new recipient. The model will consider the amount, time, recipient history and recent activity together. A large payment alone does not prove fraud.

The planned output is either **Flag for review** or **No flag**. This educational prototype will run offline and will have no access to live payments.

## Proposed dataset

Each row in `data/upi_transactions.csv` will represent one simulated transaction. All history fields will use only information available before that payment.

| Column | Meaning | Example |
| --- | --- | --- |
| `amount_inr` | Payment amount in rupees | 25000 |
| `hour_ist` | Hour of day in India, from 0 to 23 | 2 |
| `payment_type` | Person-to-person or person-to-merchant | P2P |
| `new_receiver` | First payment to this recipient, 1 for yes and 0 for no | 1 |
| `prior_count_24h` | Sender's payments in the previous 24 hours | 3 |
| `avg_amount_30d` | Sender's average payment over the previous 30 days | 400 |
| `failed_attempts_1h` | Failed attempts in the previous hour | 2 |
| `is_fraud` | Target label, 1 for simulated fraud and 0 for legitimate | 1 |

### Sample CSV

```csv
amount_inr,hour_ist,payment_type,new_receiver,prior_count_24h,avg_amount_30d,failed_attempts_1h,is_fraud
25000,2,P2P,1,3,400,2,1
350,13,P2M,0,2,420,0,0
25000,10,P2P,0,1,22000,0,0
```

These fictional rows illustrate the format. The training dataset will need many more examples of both classes. Keep real UPI IDs, phone numbers, bank records and credentials out of the repository.

## Training and evaluation plan

1. Use Python and pandas to check the data for missing values, invalid entries and class imbalance.
2. Separate the target column from the inputs. Split the data into training, validation and test sets while preserving the fraud rate in each set.
3. Fit missing-value handling and payment-type encoding on the training set using a scikit-learn pipeline.
4. Train three Random Forest models using the same split and random seed. Compare them on the validation set.
5. Choose a decision threshold on the validation set, then evaluate the selected model once on the held-out test set.

## Model versioning

Each experiment will change one setting at a time. The table lists planned runs.

| Git tag | Trees | Maximum depth | Purpose |
| --- | ---: | ---: | --- |
| `v1.0` | 50 | 5 | Establish a baseline |
| `v1.1` | 100 | 5 | Test whether more trees help |
| `v1.2` | 100 | 10 | Test whether deeper trees help |

Save each fitted pipeline with Joblib under a versioned name such as `models/upi_rf_v1.0.joblib`. Record the dataset version, seed, settings, threshold and validation metrics in `results/experiments.csv`. Tag the corresponding Git commit and attach the saved pipeline to the matching GitHub release.

### How to judge a model

- **Precision** measures how many flagged payments are labelled as fraud.
- **Recall** measures how many labelled fraud cases the model catches.
- **F1 score** combines precision and recall into one measure.
- **Confusion matrix** shows the counts of missed fraud cases and false alarms alongside correct predictions.

If only 1% of payments are fraudulent, a model that flags nothing achieves 99% accuracy and catches zero fraud cases. This is why the comparison will include precision and recall. Results on synthetic data cannot establish performance on real UPI transactions.

## Contributing the first dataset

Clone the repository using its GitHub URL. From the cloned folder, create a branch.

```bash
git switch -c data/add-sample-transactions
```

Create `data/upi_transactions.csv` using the sample format above. Then commit and push the file.

```bash
git add data/upi_transactions.csv
git commit -m "Add synthetic UPI transaction samples"
git push -u origin data/add-sample-transactions
```

Open a pull request against the default branch. Ask a teammate to check the column names, labels and sample values before merging.
