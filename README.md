# DilSeCare

An AWS PartyRock caregiver burnout check-in app designed to help caregivers spot early physical and emotional strain, prepare for short doctor visits, ask family for relief, and take a calm mental reset.

## Dashboard Preview
![DilSeCare Dashboard](dilsecare_1.png)
![DilSeCare Dashboard](dilsecare_2.png)
![DilSeCare Dashboard](dilsecare_3.png)

## Live App & Demo Access
- **PartyRock App:** `https://partyrock.aws/u/Agamani/8Y2RbQZGgJaZ/DilSeCare`


> **Note on PartyRock Access:** Public links load the app layout, while generating new AI outputs on PartyRock requires signing in to an authenticated account. Include a snapshot link and screenshots in hackathon submissions for instant review.

## Inputs
- **Caregiving Role** (Dropdown, e.g., *Elder Care*, *Post-Surgery Recovery*, *Chronic Illness*)
- **Sleep Hours** (Slider, `0–12`)
- **Stress Level** (Slider, `0–10`)
- **Daily Routine** (Text input)
- **How I Feel** (Text input)

## Outputs
- **Health Check Result:** Classifies burnout/urgency status (*Low Risk*, *Check with a Doctor Soon*, or *Get Support Now*) with a short rationale and 3 actionable steps.
- **Ready-to-Share Doctor Summary:** Generates a concise 3-bullet clinical summary (*Primary Symptoms & Duration*, *Caregiving Load & Sleep*, *Key Question to Ask the Doctor*) for a 5-minute visit.
- **Text a Family Member:** Drafts a natural, low-guilt message requesting short-term coverage or rest.
- **Your Calm Break Visual:** Generates a soft, calming illustration tied to the caregiver's current state.

## Sample Test Scenarios
1. **Low Risk:** `Elder Care`, `7` hrs sleep, `3/10` stress, steady routine, feeling calm/rested.
2. **Check with a Doctor Soon:** `Elder Care`, `4` hrs sleep, `7/10` stress, 11-hour care load, back pain and skipped meals.
3. **Get Support Now:** `Elder Care`, `2` hrs sleep, `10/10` stress, continuous night monitoring with zero relief and severe exhaustion.

## Disclaimer
DilSeCare is a support and reflection prototype—not a medical device or a substitute for professional medical, mental health, or emergency care.
