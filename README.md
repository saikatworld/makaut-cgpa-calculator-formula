# MAKAUT CGPA to Percentage Formula (JS / TypeScript)

Lightweight reference implementation of the official **MAKAUT (Maulana Abul Kalam Azad University of Technology)** CGPA, SGPA, YGPA, and DGPA to percentage conversion formula.

🔗 **Live Interactive Calculator (CGPA → %, Reverse % → CGPA & Semester SGPA):**
[https://www.mycollegegyd.com/tools/makaut-cgpa-to-percentage-calculator](https://www.mycollegegyd.com/tools/makaut-cgpa-to-percentage-calculator)

## Official Formula
- **CGPA to Percentage:** `Percentage = (CGPA - 0.75) × 10`
- **Percentage to CGPA:** `CGPA = (Percentage / 10) + 0.75`

## Quick Conversion Chart
| MAKAUT CGPA | Equivalent Percentage |
| :---: | :---: |
| 6.50 | 57.50% |
| 7.00 | 62.50% |
| 7.50 | 67.50% |
| 8.00 | 72.50% |
| 8.50 | 77.50% |
| 9.00 | 82.50% |

## Usage (TypeScript)
```ts
export const makautCgpaToPercentage = (cgpa: number): number =>
  Number(((cgpa - 0.75) * 10).toFixed(2));

export const makautPercentageToCgpa = (percent: number): number =>
  Number(((percent / 10) + 0.75).toFixed(2));
```

Maintained alongside the [MyCollegeGYD MAKAUT CET & Admission Portal](https://www.mycollegegyd.com/admissions/exams/makaut-common-entrance-test).
