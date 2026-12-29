# Test Cases

## Hospital Management System

| ID | Test Case | Input | Expected Result |
|---|---|---|---|
| 1 | Display patients | 1 | All 3 patients displayed |
| 2 | Display doctors | 2 | All 3 doctors displayed |
| 3 | Display departments | 3 | All departments displayed |
| 4 | Display appointments | 4 | All appointments displayed |
| 5 | Find person | 5, 1 | Patient information displayed |
| 6 | Add charge | 6, 1, 2000 | Balance becomes 7000 |
| 7 | Pay bill | 7, 1, 3000 | Balance becomes 4000 |
| 8 | Excessive payment | 7, 1, 5000 | Operation rejected |
| 9 | Negative charge | 6, 1, -100 | Operation rejected |
| 10 | Zero charge | 6, 1, 0 | Operation rejected |
| 11 | Invalid amount | 6, 1, NaN | Operation rejected |
| 12 | Update specialization | 8, 4, Surgeon | Specialization updated |
| 13 | Invalid ID | 5, 999 | Person not found |
| 14 | Invalid menu input | abc | Invalid input message |
| 15 | Exit | 0 | Goodbye message |
| 16 | Empty name | "" | Default name retained |
| 17 | Invalid age | -5 or 150 | Invalid age rejected |
| 18 | Negative salary | -100 | Invalid salary rejected |

## Confirmed Test Results

- Invalid menu input: Passed
- Program exit: Passed
- Name validation: Passed
- Age validation: Passed
- Salary validation: Passed

## Conclusion

The application demonstrates object-oriented
programming concepts, data validation,
object relationships, and menu-based interaction.
