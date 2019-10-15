# t_activityofcounseling

Table that contains information about the various pre-ART sessions of patient.

| Field Name                         | Type         | Length | Variable Description                                     | Options           |
|------------------------------------|--------------|--------|----------------------------------------------------------|-------------------|
| wentforadvice (idaconselhamento)   | Long Integer | 4      | Numeric value that automatically increment - primary key | -                 |
| nid (nid)                          | Text         | 50     | Patient de-identified ID - related to table t_paciente   | -                 |
| date (data)                        | Date/Time    | 8      | Date when the session occurred                           | -                 |
| Nrssessao (Nrssessao)              | Long Integer | 1      | Session number                                           | 1, 2, 3, 4, 5     |
| activity type (Tipo de actividade) | Text         | 50     | Type of session                                          | Group, Individual |
| showed up                          | Yes/No       | 1      | Answer to the question if patients presented a confident | True, False       |