AdultraScan: Powder Screening

A browser-based prototype that screens photos of red chilli powder and turmeric powder for visual signs of adulteration. It runs entirely in the browser: no server, no installation, and your photos never leave your device.

Live demo: https://adultrascan.netlify.app/

⚠️ This is a visual screening prototype, not a certified food-testing device. A photo cannot confirm chemical adulterants, contamination or food safety. Treat every result as preliminary and confirm concerns through an accredited food-testing laboratory.

<!-- Add 2-3 screenshots here, e.g. ![Result screen](screenshots/result.png) -->
Why this project

Adulteration of spices (for example brick powder or sawdust in chilli, or flour in turmeric) is a common food-safety concern, and lab testing is not something most people can do at home. AdultraScan explores how far a simple photo and basic image analysis can go as a first, low-cost screening step.

How it works
Choose a product (red chilli or turmeric).
Upload a close-up, evenly lit photo of the powder.
The app extracts 336 image features from the photo:
colour statistics in CIE Lab space (mean, spread, percentiles)
a gradient histogram (fine detail / graininess)
Local Binary Pattern texture features
a 64-bin RGB colour histogram
A logistic regression classifier (pure vs adulterated), trained with zoom, brightness and colour augmentation, gives the screening result.
The app also shows the closest reference image, an anomaly map (red = off-colour regions) and a comparison table.

Users can also load their own labelled dataset (a .zip or folder with one sub-folder per class); a model is then trained directly in the browser.

Tech: HTML, CSS, JavaScript (no frameworks), JSZip for dataset loading. Hosted on Netlify.

Datasets
Product	Source	Size used
Red chilli powder	Red Chilli Adulteration: Digital image Dataset (DS-KT-1.0), Mendeley Data, DOI 10.17632/ppy7vg8h7z.2, CC BY 4.0	4,245 training images
Turmeric powder	Turmeric adulterated with flour, Mendeley Data, DOI 10.17632/k69rvfp8wb.1 <!-- TODO: verify this DOI is the dataset you used -->	105 unique images (12 pure)

Only these two products are supported because they are the ones for which I could find suitable public reference datasets.

Results
Product	Evaluation	Pure recognised	Adulterated detected
Red chilli	Held-out test set (600 images)	86.7%	88.6%
Red chilli	Test set with changed zoom / brightness / colour	63.3%	87.9%
Turmeric	Grouped cross-validation (105 images)	87.5%	97.2%
Limitations
Small turmeric dataset: only 105 unique images and 12 pure samples, so the turmeric numbers are not very reliable.
Sensitive to photo conditions: when zoom, lighting or colour change, chilli "pure" recognition drops to about 63%. Photos taken with a phone in different lighting may give less reliable results than the dataset images.
Only visual cues: the app cannot detect chemical adulterants such as synthetic dyes or heavy metals.
Two products only, and the adulterant types are limited to those present in the datasets.
Future work
Test and improve with my own phone photos under varied lighting.
Add more products as suitable public datasets become available.
Add a guided photo-capture step (background, distance, lighting) to improve consistency.
Author

Deepshikha Sisodiya, B.Tech Biotechnology, IMS Engineering College (AKTU) LinkedIn: https://linkedin.com/in/deepshikha-sisodiya-2502213b0

Acknowledgements

Datasets are from Mendeley Data under CC BY 4.0; please cite the original dataset authors if you reuse them.
