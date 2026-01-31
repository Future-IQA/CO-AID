# Dataset for Anonymous Review

This repository contains the dataset and supplementary materials used in an anonymous submission under double-blind review.

All identifying information has been removed to comply with the double-blind review policy.

---

## Overview

This dataset supports the study of **When Composition Doesn't Add Up: Humans Identifying Defects in AI-Generated Images**.

The dataset includes:
- Image-level identifiers
- Participant-level annotations
- Global defect labels
- Localized defect annotations (normalized coordinates)

The dataset is intended **solely for academic research and peer review purposes**.

---

## Dataset Structure

```text
.
├── data/
│   ├── annotations.csv
│   ├── images/
│   │   ├── 001.png
│   │   ├── 002.png
│   │   └── ...
├── supplementary/
│   ├── additional_analysis.pdf
│   └── ...
├── README.md
├── LICENSE

---

## Data Description

The primary annotation file is: data/annatations.csv
Each row corresponds to one annotation record.

### Column Name	Description
record_id	Unique identifier for each annotation record
image_id	Identifier of the image
participant_id	Anonymous participant identifier
Global Defects	List of global defect reasons (if any)
Local Defects	List of local defect locations and reasons (if any)

###Global Defects
Stored as a list of global defect reason labels.
If no global defect is reported, the field is marked as NA.

###Local Defects
Local defects are represented as a list of dictionaries, where each entry contains:
-Normalized coordinates (px, py)
-Reason labels
If no local defect is reported, the field is marked as NA.