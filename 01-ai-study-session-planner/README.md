# AI Study Session Planner

A reusable no-code generative AI study-planning application built with AWS PartyRock (an Amazon Bedrock playground) for the Udacity AWS AI Practitioner Challenge, completed on June 29, 2026.

[Open the original app](https://partyrock.aws/u/Hassan177/TyH3wcUen/AI-Study-Session-Planner) · [Course completion certificate](https://www.udacity.com/certificate/e/790e021c-2d08-11f1-98b9-fb98dab89ba5)

## Project overview and objectives

Planning a focused study session can require repeated instructions and manual effort. This application offers a reusable, structured interface designed to generate a personalized study schedule, priorities and a short knowledge check. It is an educational prototype, not a standalone software package or a substitute for a teacher.


## Tools and technologies

- AWS PartyRock and its Whiskers app-building assistant
- Amazon Bedrock-backed generative AI
- No-code widgets, reusable prompt templates and variable references
- Structured inputs and parallel AI-powered text outputs

## Application architecture

| Input widget | Description |
| --- | --- |
| Study Subject or Topic | Topic to study |
| Available Study Time in Minutes | Time budget |
| Current Knowledge Level | Learner's selected level |
| Study Goal | Intended learning outcome |

| Output widget | Input dependencies |
| --- | --- |
| Personalized Study Session Plan | Subject, time, level, goal |
| Key Topics and Study Priorities | Subject, time, level, goal |
| Quick Knowledge Check | Subject, level, goal |

The three outputs run from shared input variables; they are not chained sequentially. The prompt for the knowledge check requests exactly five questions and an answer section.


## Methodology and original prompts

The project followed the challenge's no-code build, customize, test, reflect and share workflow. Rather than writing the same instructions each time, the app exposes variables as input fields. Its three original prompts were transcribed from the visible read-only configuration in December 2026: [original prompts](prompts.md).


The study-plan configuration displayed Claude Sonnet 5 and temperature 0.7 at inspection. This is a December 2026 observation, not evidence of the model settings in June 2026.

## Usage

1. Open the [original PartyRock app](https://partyrock.aws/u/Hassan177/TyH3wcUen/AI-Study-Session-Planner).
2. Enter a subject, study duration, knowledge level and learning goal.
3. Select Play (PartyRock may require sign-in and available credits).
4. Review all generated suggestions and questions for accuracy and suitability.

No local installation or source code is required. No training dataset is supplied: the app uses user-provided inputs and pre-trained models.

## Results and limitations

The supplied Udacity submission record shows that the project passed on its first attempt on June 29, 2026. The public app was re-inspected on December 27, 2026. It accepted Financial Accounting, 90 minutes, Beginner and an exam-review goal; selecting Play displayed a sign-in prompt. No new generated output was obtained during this inspection. No quantitative accuracy, time-saving or usability evaluation is claimed. Outputs require human review and can contain errors.

## Author and acknowledgments

**Hassan Ali Mohammed Aboelill**  
Teaching Assistant | Accounting & Auditing | Financial Engineering | Data Science & Financial Analytics

Built as a learning project in the Udacity AWS AI Practitioner Challenge. AWS PartyRock and Amazon Bedrock are third-party services. Original interface screenshots are retained privately; the live application is linked above. Third-party names and interface assets remain subject to their respective rights. No blanket reuse or software license is asserted. No course materials or platform source code are redistributed.
