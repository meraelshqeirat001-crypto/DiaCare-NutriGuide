# DiaCare NutriGuide

GitHub Pages-ready bilingual Arabic/English nursing education web app.

## Included
- Expanded meal checker with Arabic/international sample foods, custom food entry, diabetes type, estimated kcal, carbohydrates, 15 g carb choices and saturated fat.
- Daily meal log with total recorded carbohydrates (local browser storage).
- Plate camera preview (mobile rear-camera capture where supported), local-only image preview, and user-assisted food/portion assessment.
- AI integration-ready interface: automatic image recognition is intentionally disabled until a secure vision API backend is configured.
- ABCD assessment: BMI, BMI-22 reference weight, estimated energy, editable 50/20/30 macro distribution, HbA1c/FBS/PPBS/lipid entry and symptom checklist.
- Initial ABCD nutrition assessment interface with BMI and estimated energy calculation.
- Diabetes-friendly plate guide.
- Educational evidence-based nursing care plan examples.
- Patient summary and print-to-PDF.
- Local browser storage for nursing notes; no account or server database.
- PWA manifest and service worker for basic offline access after first load.

## Publish on GitHub Pages
1. Create a GitHub repository named `DiaCare-NutriGuide`.
2. Upload all files and folders from this ZIP (keep `index.html` at the repository root).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select **main** and **/(root)**, then Save.
6. Wait for deployment and open the published URL.

## Plate camera demo and future AI connection
The camera feature currently captures or selects a plate photo and previews it locally on the device. The user must manually select the food and enter an approximate portion in grams; the app then runs its existing nutrition estimate. The image is not uploaded, and no automatic food recognition or image-based weight estimation is performed in this version. This is deliberate so the app does not present guessed image recognition as a real AI result.

To enable real AI image analysis later, configure a secure server-side endpoint (for example, a Cloudflare Worker) that stores the API credential as a server secret. Never put a private API key in `index.html`, JavaScript delivered to browsers, or a public GitHub repository. The endpoint should return clearly labeled candidate foods and uncertainty ranges; the patient should confirm foods and portions before nutrition totals are calculated.

## Important clinical limitations
This is an educational prototype, not a medical device or clinical decision-support system. Food values are approximate illustrative values and must be checked against product labels or validated nutrition databases. GI descriptions are qualitative and may vary. Energy and carbohydrate calculations are educational estimates, not individualized prescriptions. Do not change medication or insulin based on this app. Clinical use requires review by qualified clinicians and a dietitian.

## References for project review
- American Diabetes Association. Standards of Care in Diabetes (current annual edition): https://diabetesjournals.org/care/issue
- American Diabetes Association. Diabetes Food Hub: https://diabetesfoodhub.org/
- Centers for Disease Control and Prevention. Diabetes Meal Planning: https://www.cdc.gov/diabetes/healthy-eating/
- USDA FoodData Central: https://fdc.nal.usda.gov/

## Data notes
The sample food database contains approximate illustrative per-100 g values, not laboratory-verified exact values. Custom foods require the user to enter values from a product label or validated recipe calculation. GI is descriptive where reliable values are unavailable. The 50/20/30 macronutrient split is an editable educational starting point, not a universal ADA prescription.
