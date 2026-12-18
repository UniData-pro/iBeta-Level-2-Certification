# iBeta Level 2 Dataset: Presentation Attacks Liveness Detection & Verifications

iBeta Level 2 Dataset contains **54,680 videos** of **101 people**: genuine recordings and **9 presentation attack scenarios** with 2D printed masks, cloth masks, latex and silicone masks. It is built for **presentation attack detection (PAD)** and **liveness detection** testing to **iBeta Level 2 (ISO/IEC 30107-3)** requirements. – **[Get the full dataset](https://unidata.pro/datasets/ibeta-level-2-video-attacks/?utm_source=github&utm_medium=referral&utm_campaign=ibeta-level-2)**

## Example of videos in the dataset
![](iBeta_Level_2_Dataset_collage_main.jpg)

## Dataset at a glance
| | |
|---|---|
| Videos | 54,680 |
| People | 101 (372–690 videos per person, median 492) |
| Attack scenarios | 10: 1 genuine + 9 attacks |
| Age | 18–65 years, median 26 |
| Gender | Female 62 · Male 39 |
| Ethnicity | European |
| Devices | Samsung Galaxy A53, Xiaomi Redmi Note 12 Pro+, iPhone 14, OPPO A18 |
| Resolution | 1280×720 to 3840×2160, horizontal and vertical |
| Formats | MP4, MOV |
| Backgrounds | 10 types + recordings without background |
| Camera views | 7 |
| Accessories | 36 items: wigs, glasses, beards, hats and caps, scarves, hoods |

## Attack scenarios
| # | Scenario | Videos |
|---|---|---|
| 1 | Real person, no attack | 9,090 |
| 2 | 2D mask on a table, cut along the outline; photo taken without accessories, accessories added later | 7,999 |
| 3 | 2D mask on a person, cut along the outline; photo taken without accessories, accessories added later | 9,690 |
| 4 | 2D mask on a person, cut along the outline, no accessories | 1,616 |
| 5 | 2D mask on a table, cut along the outline; photo taken with accessories | 3,994 |
| 6 | 2D mask on a table, not cut along the outline; photo taken with accessories | 3,940 |
| 7 | Same as 6, second device | 3,940 |
| 8 | Latex or silicone mask | 2,661 |
| 9 | Same as 8, second device | 2,660 |
| 10 | Cloth mask on a person | 9,090 |

## Dataset statistics
![](STATS_IMAGE_URL)

| | |
|---|---|
| Scenarios | Real person 17% · 2D printed masks 57% · Cloth masks 17% · Latex and silicone masks 10% |
| Camera views | Very close 45% · From below 19% · At eye level 19% · Close 12% · Above 4% · Left and right <1% each |
| Devices | Xiaomi Redmi Note 12 Pro+ 30% · Samsung Galaxy A53 30% · iPhone 14 29% · OPPO A18 12% |
| Resolution | 3840×2160 71% · 2160×3840 16% · 1920×1080 12% · 1280×720 <1% |
| Backgrounds | No background 14% · Brick wall 11% · Red fabric 10% · Yellow fabric 10% · Black, white and dark gray photo backgrounds 9% each · Blue fabric 9% · Wallpaper 9% · Dark blue photo background 8% |
| Accessories | Wig 73% · Glasses 37% · Hat or cap 19% · Beard 19% · Scarf 16% · Hood 15% · None 8% (one video can include several) |

## Use cases
- Training and testing liveness detection and face anti-spoofing models
- Checking a PAD system against iBeta Level 2 (ISO/IEC 30107-3) attacks before lab testing
- Comparing attack detection across devices, camera views, backgrounds and accessories

## Metadata
| Field | Description |
|---|---|
| id_person | Unique ID of the person |
| gender | Gender: male or female |
| age | Age in years |
| ethnicity | Ethnicity (European) |
| Attack_Number | Attack scenario, 1–10 |
| Attack Explanation | Text description of the scenario |
| View | Camera angle: very close, close, at eye level, from below, above, on the left, on the right |
| Video | Number of the video in the person's session |
| Background Type | Background behind the person or the mask |
| Attribute | Accessories on the person or on the printed photo (wig, glasses, beard, hat or cap, scarf, hood, with item numbers), or "Without attributes" |
| Phone Model | Recording device |
| Resolution | Video resolution |

The preview file `MetaData_for_samples.xlsx` has no gender, age and ethnicity columns, names the View column Angle and adds Source and Path.

## Data collection
Recorded by the UniData team in a rented studio.

## 💵 Buy the Dataset
This is a limited preview: 166 videos of attacks 1–9 with metadata. To access the full dataset, please contact us at [https://unidata.pro](https://unidata.pro/datasets/ibeta-level-2-video-attacks/?utm_source=github&utm_medium=referral&utm_campaign=ibeta-level-2) to discuss your requirements and pricing options.

## Similar Datasets
- [iBeta Level 1 Dataset](https://unidata.pro/datasets/ibeta-level-1-video-attacks/?utm_source=github&utm_medium=referral&utm_campaign=ibeta-level-2)
- [Fabric Masks and Disguise Presentation Attack Dataset](https://unidata.pro/datasets/fabric-masks-and-disguise-presentation-attack-dataset/?utm_source=github&utm_medium=referral&utm_campaign=ibeta-level-2)
- [Asian Face Presentation Attack Detection Dataset](https://unidata.pro/datasets/asian-face-presentation-attack-detection/?utm_source=github&utm_medium=referral&utm_campaign=ibeta-level-2)
- [African Face Presentation Attack Detection Dataset](https://unidata.pro/datasets/african-face-presentation-attack-detection/?utm_source=github&utm_medium=referral&utm_campaign=ibeta-level-2)
- [Latino Face Presentation Attack Detection Dataset](https://unidata.pro/datasets/latino-face-presentation-attack-detection/?utm_source=github&utm_medium=referral&utm_campaign=ibeta-level-2)
- [Anti-Spoofing Real Videos Dataset](https://unidata.pro/datasets/face-anti-spoofing/?utm_source=github&utm_medium=referral&utm_campaign=ibeta-level-2)
- [Synthetic Passports Dataset](https://unidata.pro/datasets/synthetic-passports/?utm_source=github&utm_medium=referral&utm_campaign=ibeta-level-2)

## 🌐 [UniData](https://unidata.pro/datasets/ibeta-level-2-video-attacks/?utm_source=github&utm_medium=referral&utm_campaign=ibeta-level-2) provides high-quality datasets, content moderation, data collection and annotation for your AI/ML projects
