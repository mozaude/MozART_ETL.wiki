# Table: t_ counseling

Table that contains patient information about the summary of pre - ART counseling

| Field Name                                | Type         | Length | Variable Description                                                             | Options                |
|-------------------------------------------|--------------|--------|----------------------------------------------------------------------------------|------------------------|
| wentforadvice (idaconselhamento)          | Long Integer | 4      | Numeric value that automatically increment - primary key                         | -                      |
| nid (nid)                                 | Text         | 50     | Patient de-identified ID - related to table t_paciente                           | -                      |
| medicalcriteria (criteriamedicos)         | Text         | 50     | Answer to the question: "Does the patient meet the clinical criteria?”           | Yes, No , I don’t know |
| concepts (conceitos)                      | Yes/No       | 1      | Answer to the question: "Do you understand the general concepts?"                | True, False            |
| interested (interessado)                  | Yes/No       | 1      | Answer to the question: “Are you interested in taking ARV?"                      | True, False            |
| confident (confidente)                    | Yes/No       | 1      | Answer to the question: "Did you present a confidant?"                           | True, False            |
| aparecargularmente (apareceregularmente)  | Yes/No       | 1      | Answer to the question: “Can you come regularly to HDD for follow-up?"           | True, False            |
| riscopobreaderencia (riscopobreaderencia) | Yes/No       | 1      | Answer to the question: “Are there any risks of poor adherence?"                 | True, False            |
| regimetration (regimetratamento)          | Yes/No       | 1      | Answer to the question: "Do you see well your treatment regimen?"                | True, False            |
| readytarv (prontotarv)                    | Yes/No       | 1      | Answer to the question: “Is the patient ready to take antiretroviral treatment?" | True, False            |
| Earlydate (datapronto)                    | Date/Time    | 8      | Date when the counselor determined that the patient is ready to start ART        | -                      |
| Obs                                       | Memo         | -      | Comments                                                                         | -                      |