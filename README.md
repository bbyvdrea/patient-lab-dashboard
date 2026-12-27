# Clara Health

*Your health, made clearer.*

*Tu salud, con claridad.*

**Designed by Andrea Escamilla**

## About the Project

Clara Health is a bilingual, patient-facing SMART on FHIR application designed to make health information more accessible, understandable, and approachable.

Developed through a health informatics learning project, Clara Health combines healthcare interoperability with patient-centered design, health literacy, and language accessibility.

## Design Motivation

As a bilingual health informatics professional, I recognize the importance of reducing language barriers in healthcare. Patients should be able to navigate their health information in a language they feel comfortable using.

Clara Health reflects my interest in creating healthcare technology that prioritizes accessibility, usability, and patient empowerment.

The forest green, sage, and cream color palette was selected to create a calm, welcoming healthcare experience.

## Live Application

[Launch Clara Health](https://bbyvdrea.github.io/patient-lab-dashboard/launch.html)

## Key Features

- English and Spanish interface options
- Persistent language preferences
- Patient-centered dashboard
- SMART on FHIR authentication
- Patient demographics and laboratory results
- International Patient Summary (IPS)
- Encrypted SMART Health Links (SHL)
- Scannable QR codes for health information sharing
- Patient-level, read-only clinical access
- Sign-out functionality

## Technical Architecture

- HL7 FHIR R4
- SMART on FHIR
- OAuth 2.0
- International Patient Summary (IPS)
- JSON Web Encryption (JWE)
- SMART Health Links
- HTML, CSS, and JavaScript
- GitHub Pages

## FHIR Resources

The application requests read-only access to the following patient-level FHIR resources:

| Resource | Purpose |
|---|---|
| Patient | Patient demographics |
| Observation | Laboratory results and vital signs |
| Condition | Medical conditions |
| AllergyIntolerance | Allergies and intolerances |
| MedicationRequest | Medication information |
| Immunization | Immunization records |

## How to Use

1. Open the live application.
2. Sign in through the SMART Health IT sandbox.
3. Select a demonstration patient.
4. Review patient information and recent results.
5. Switch between English and Spanish.
6. Generate a SMART Health Link.
7. Scan the QR code to view the International Patient Summary in an external viewer.
8. Sign out when finished.

## Project Files

| File | Purpose |
|---|---|
| index.html | Bilingual patient dashboard and health information sharing |
| launch.html | SMART authentication and patient launch |
| health.html | Hosting health check |
| .nojekyll | GitHub Pages static hosting configuration |
| README.md | Project documentation |

## Security and Privacy

Clara Health requests read-only clinical permissions and uses encrypted SMART Health Links to demonstrate health information sharing.

This application is intended for educational and demonstration purposes using synthetic patient data. It is not intended for clinical use or the storage or sharing of real patient information.

## Current Limitations

- Clinical information depends on available sandbox data.
- Some original clinical values and terminology remain in English.
- The external IPS viewer has its own language and display settings.
- The application is an educational prototype, not a production healthcare system.

## Personal Contributions

Building upon the original SMART Patient App starter repository, I customized the application through:

- Clara Health branding and visual identity
- English and Spanish interface localization
- Patient-centered visual design
- Persistent language selection
- Integration testing of the redesigned patient workflow
- Project documentation

AI-assisted development tools supported code customization and documentation.

## Acknowledgments

This project builds upon the original SMART Patient App starter repository and uses the SMART Health IT sandbox, HL7 FHIR standards, and SMART Health Link demonstration services.

## Future Enhancements

- Expanded Spanish clinical terminology
- Improved accessibility testing
- Laboratory result visualization
- Patient-friendly educational resources
- Enhanced mobile responsiveness

---

**Andrea Escamilla**

Health Informatics | Healthcare Interoperability | Patient-Centered Technology

*Bridging healthcare, technology, and language accessibility.*
