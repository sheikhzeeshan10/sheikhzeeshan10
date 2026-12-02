# 🧭 GitHub account review

## 📚 Repositories I can access

I can see these **nine public repositories**. The first eight are project repositories; the last is your GitHub profile README repository.

1. [`Autonomous_vehicle_LKAS`](https://github.com/sheikhzeeshan10/Autonomous_vehicle_LKAS)
2. [`Data-Analytics-and-Programming-Assignments`](https://github.com/sheikhzeeshan10/Data-Analytics-and-Programming-Assignments)
3. [`donkeydocs`](https://github.com/sheikhzeeshan10/donkeydocs) — fork
4. [`E_learning_Fake_data_populated_using-FAKER`](https://github.com/sheikhzeeshan10/E_learning_Fake_data_populated_using-FAKER)
5. [`gender_detection_using_CNN`](https://github.com/sheikhzeeshan10/gender_detection_using_CNN)
6. [`RSA-Cryptography_small_project`](https://github.com/sheikhzeeshan10/RSA-Cryptography_small_project)
7. [`SQLite-SQL-Assignments`](https://github.com/sheikhzeeshan10/SQLite-SQL-Assignments)
8. [`Twitter_sentimental_analysis`](https://github.com/sheikhzeeshan10/Twitter_sentimental_analysis)
9. [`sheikhzeeshan10`](https://github.com/sheikhzeeshan10/sheikhzeeshan10) — profile README repository

I could inspect repository metadata and selected root files. I did **not** have a complete view of account settings, private repositories, branch rules, security features, or all repository contents. Where I didn’t inspect a README or setting directly, I’ve said so rather than assuming it is absent.

## 1. 🗺️ Account overview

Your visible work is primarily a collection of **coursework, notebooks, and prototypes**:

- **Data and SQL:** the broad programming/data assignments, SQLite assignments, and Faker-based e-learning database.
- **Machine learning and computer vision:** lane-keeping assistance, CNN image classification, and Twitter text analysis.
- **Python:** an educational RSA implementation.
- **Forked project:** DonkeyCar documentation.

Jupyter notebooks are prominent. The inspected files also show Python, SQL, SQLite, Power BI, Azure Data Factory resources, TensorFlow/Keras, OpenCV, scikit-learn, and TextBlob.

**Maintenance and organization:** Repository metadata reports same-day pushes for several projects on Dec 2, 2026, while the `donkeydocs` fork reports a 2023 push. This is an activity signal, not proof that the projects are tested or actively maintained. The two assignment repositories are related in theme, but the inspected files show different material; they don’t appear to be direct duplicates.

Most project repositories have **no description, topics, or license** in the visible metadata. The `donkeydocs` fork has a description. No open issues were reported in the metadata I could access. I could not verify branch protections, Actions workflows, security features, or the account’s profile settings.

## 2. 🔎 Repository-by-repository review

| Repository | Purpose and what’s set up | Most useful improvement |
|---|---|---|
| [`Autonomous_vehicle_LKAS`](https://github.com/sheikhzeeshan10/Autonomous_vehicle_LKAS) | OpenCV lane detection and CNN steering-angle prediction. It has a README, requirements file, notebooks, model files, a presentation, and a note that training data is private. | Keep dataset/model prerequisites and evaluation limits prominent; confirm the README’s notebook and model paths match the repository. Preserve the prototype safety warning. |
| [`Data-Analytics-and-Programming-Assignments`](https://github.com/sheikhzeeshan10/Data-Analytics-and-Programming-Assignments) | Root files include notebooks, Power BI reports, SQL/database materials, Linux tasks, and Azure Data Factory-related directories. A README exists, but I did not inspect its contents. | Add a clear contents map and links to the strongest work. Distinguish assignments from reusable projects so reviewers can quickly find the relevant examples. |
| [`donkeydocs`](https://github.com/sheikhzeeshan10/donkeydocs) | A fork of `autorope/donkeydocs`, described as DonkeyCar documentation. Metadata shows a 2023 push and disabled issues. | Clarify whether the fork is a contribution workspace or independently maintained. If it was just for contributions, link to upstream and the relevant contribution. |
| [`E_learning_Fake_data_populated_using-FAKER`](https://github.com/sheikhzeeshan10/E_learning_Fake_data_populated_using-FAKER) | Faker/Jupyter notebooks generate e-learning data and store it in SQLite. Its README documents entities, notebooks, setup caveats, and limitations. | Verify that database contents and notebook outputs contain only synthetic values. Add a reproducible dependency file when the environment is confirmed. |
| [`gender_detection_using_CNN`](https://github.com/sheikhzeeshan10/gender_detection_using_CNN) | Training and inference notebooks, example images, and a README describing a two-class appearance-based model. The README notes that the training dataset and saved model are not included. | Document dataset provenance and license, dependencies, and evaluation methodology. Keep the distinction between appearance-based labels and gender identity clear. |
| [`RSA-Cryptography_small_project`](https://github.com/sheikhzeeshan10/RSA-Cryptography_small_project) | A small Python implementation with a detailed README explaining RSA concepts and limitations. | The educational-use warning is useful. Add a small test or verified example if you want to make the behavior easier to reproduce; don’t present it as production-safe cryptography. |
| [`SQLite-SQL-Assignments`](https://github.com/sheikhzeeshan10/SQLite-SQL-Assignments) | SQLite databases and DB Browser project files for Chinook and office database exercises. Its README documents setup and limitations. | Make the exercise files easy to navigate and explain that `.sqbpro` workspace files may refer to local paths. |
| [`Twitter_sentimental_analysis`](https://github.com/sheikhzeeshan10/Twitter_sentimental_analysis) | Notebooks, CSV data, requirements, and a README covering TextBlob exploration and supervised classification. The README flags uncertainty about data labels and reuse terms. | Verify dataset source, label meanings, and redistribution terms before promoting results. Make notebook data paths consistent and accurately describe the classifier used. |
| [`sheikhzeeshan10`](https://github.com/sheikhzeeshan10/sheikhzeeshan10) | The profile README repository exists and currently contains GitHub’s starter template. | Replace the template with a short, factual introduction and selected project links. The proposed draft is below. |

## 3. ✅ Prioritized action plan

### 🚨 Urgent: check data and claims

1. **E-learning data:** Confirm database records and saved notebook outputs are synthetic. The project includes credential-like fields, so ensure none are real or reused credentials.
2. **Twitter analysis:** Confirm data provenance, label definitions, and redistribution rights before making public performance claims.
3. **CNN classification:** Keep claims limited to the data and run that were actually evaluated; the README says the original training data and model are absent.

### ⭐ High-value: make the profile easier to evaluate

1. Replace the profile README starter text with a factual project overview.
2. Add concise descriptions and relevant topics to repositories.
3. Improve the broad assignments repository’s contents map and link the two SQL-related repositories to one another.
4. For notebook projects, clearly state what can be run with the files included and what requires local data or models.

### 🧹 Optional: add maintenance structure where it fits

- Consider lightweight notebook or import checks for projects that can run without private datasets. Avoid CI that implies full model training was validated when it was not.
- Consider branch rules for repositories receiving ongoing contributions; don’t impose them across all repositories without a reason.
- Add issue or pull request templates only if you intend to accept issues or contributions.
- Use releases for versioned, reproducible projects, not just to make coursework look formal.
- A license is not visible for these repositories. Choose one only after deciding what reuse permissions you want to grant.

## 4. ⚙️ GitHub setup recommendations

- **Descriptions and topics:** The largest visible presentation gap; suggestions are below.
- **Default branches:** Most use `main`; the assignment repositories and `donkeydocs` use `master`. This is not a problem by itself. Standardize only if useful and after considering existing links and workflows.
- **Branch protection/rulesets:** Not visible to me, so I can’t report their current state. Consider them selectively for actively maintained projects.
- **Security features:** I couldn’t verify secret scanning, push protection, Dependabot, or code scanning. Check these settings in GitHub, especially after reviewing credential-like generated data.
- **Issues, PRs, and templates:** Metadata shows issues enabled for the project repositories except the fork, and PRs enabled in the metadata. I did not verify whether templates exist.
- **Actions CI:** I did not establish whether workflows exist. For notebook projects, lightweight checks are more appropriate than expensive or data-dependent training jobs.
- **Profile presentation:** The profile README repository exists, but account bio, contact details, pinned repositories, and other profile settings were not visible to me.

## 5. ✍️ Proposed updates — for your review

These are **proposals only**. I have not edited anything in this review.

### Suggested repository descriptions and topics

| Repository | Description | Suggested topics |
|---|---|---|
| `Autonomous_vehicle_LKAS` | OpenCV lane-detection and TensorFlow/Keras steering-angle prediction prototype. | `computer-vision`, `opencv`, `tensorflow`, `jupyter`, `autonomous-driving` |
| `Data-Analytics-and-Programming-Assignments` | Coursework collection covering Python, SQL, databases, Power BI, Linux, and Azure Data Factory. | `python`, `jupyter`, `sqlite`, `power-bi`, `azure-data-factory` |
| `donkeydocs` | Fork of `autorope/donkeydocs`, the DonkeyCar documentation project. | `donkeycar`, `documentation` |
| `E_learning_Fake_data_populated_using-FAKER` | Jupyter and SQLite sandbox for generating synthetic e-learning records with Faker. | `python`, `jupyter`, `faker`, `sqlite`, `synthetic-data` |
| `gender_detection_using_CNN` | Educational TensorFlow/Keras CNN experiment using binary appearance-based face-image labels. | `computer-vision`, `tensorflow`, `keras`, `jupyter`, `machine-learning` |
| `RSA-Cryptography_small_project` | Educational Python project demonstrating RSA concepts and factorization; not for production security. | `python`, `cryptography`, `education` |
| `SQLite-SQL-Assignments` | SQLite coursework covering queries, joins, aggregates, views, and triggers. | `sqlite`, `sql`, `database`, `triggers` |
| `Twitter_sentimental_analysis` | Notebook experiments in tweet preprocessing, TextBlob sentiment analysis, and supervised text classification. | `python`, `nlp`, `textblob`, `scikit-learn`, `jupyter` |

### Proposed profile README

**Location:** `sheikhzeeshan10/sheikhzeeshan10/README.md`

```markdown
# Sheikh Zeeshan

I use GitHub to document coursework and project experiments in data analytics,
SQL, Python, machine learning, and computer vision.

## Selected projects

- **[Autonomous Vehicle LKAS](https://github.com/sheikhzeeshan10/Autonomous_vehicle_LKAS)** —
  OpenCV lane detection and CNN-based steering-angle prediction.
- **[Twitter Sentiment & Text Analysis](https://github.com/sheikhzeeshan10/Twitter_sentimental_analysis)** —
  Text preprocessing, sentiment exploration, and supervised classification experiments.
- **[E-Learning Synthetic Data](https://github.com/sheikhzeeshan10/E_learning_Fake_data_populated_using-FAKER)** —
  Faker-generated e-learning records and an SQLite database.
- **[SQLite SQL Assignments](https://github.com/sheikhzeeshan10/SQLite-SQL-Assignments)** —
  SQL joins, aggregation, views, triggers, and audit logging.
- **[RSA Cryptography Project](https://github.com/sheikhzeeshan10/RSA-Cryptography_small_project)** —
  An educational Python project exploring RSA concepts; not intended for production use.

## Technologies used in these projects

Python · Jupyter Notebook · SQL · SQLite · Pandas · NumPy ·
scikit-learn · TensorFlow/Keras · OpenCV · Faker · Power BI

These repositories are primarily coursework, experiments, and prototypes.
Some require datasets or trained models that are not included; check each
project README for setup requirements and limitations.

## More work

See [all my repositories](https://github.com/sheikhzeeshan10?tab=repositories).
```

### Possible additional README improvements

- **Assignments repository:** Add a short contents map with links to the database, Power BI, Python, and Linux materials. I did not inspect its current README text, so this is a suggested addition rather than a specific replacement.
- **E-learning repository:** Add a concise note stating that the included database and notebook outputs were reviewed for synthetic-only data—**only after you verify that**.
- **Twitter repository:** Add a source-and-label section with the dataset source, license, and meaning of each class—**after confirming those details**.
- **CNN repository:** Add an evaluation section that distinguishes recorded notebook results from reproducible results and clearly lists the missing data/model inputs.

## 🏁 Biggest opportunities

The strongest immediate improvements are to verify data and results, replace the profile template with the factual overview above, and add descriptions/topics so visitors can understand each project quickly. I made **no edits or settings changes** while preparing this review.
