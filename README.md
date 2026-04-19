# PortSwigger Academy Writeups

This repository contains detailed writeups and notes from the PortSwigger Web Security Academy labs, focusing on practical penetration testing techniques and vulnerability exploitation.

## Repository Structure

```
psa/
├── README.md
└── sqli/
    ├── 06_Determining_the_number_of_columns_required
    ├── 07_Finding_columns_with_useful_data_type
    ├── 08_UNION_attack_to_retrieve_interesting_data
    └── 09_Retrieving_multiple_values_within_a_single_column
```

## Topics Covered

### SQL Injection (SQLi)
- **06_Determining_the_number_of_columns_required**: Techniques to identify the number of columns in a SQL query using ORDER BY and UNION SELECT methods.
- **07_Finding_columns_with_useful_data_type**: Identifying which columns accept string data types for effective UNION-based attacks.
- **08_UNION_attack_to_retrieve_interesting_data**: Performing UNION SELECT attacks to extract sensitive data from database tables.
- **09_Retrieving_multiple_values_within_a_single_column**: Concatenating multiple values in a single column using database-specific operators.

## Prerequisites

- Basic understanding of web security concepts
- Familiarity with SQL injection techniques
- Burp Suite or similar web proxy tool
- Knowledge of common database systems (MySQL, Oracle, etc.)

## Usage

Each writeup contains:
- Theoretical explanation of the vulnerability
- Step-by-step laboratory procedure
- Payload examples and testing methodology
- Solutions and key takeaways

Use these writeups to:
- Learn penetration testing techniques
- Practice in a safe, legal environment
- Understand real-world vulnerability exploitation
- Prepare for bug bounty programs

## Important Notes

⚠️ **Legal Disclaimer**: This repository is for educational purposes only. All content is based on PortSwigger's Web Security Academy, which provides a safe environment for learning. Do not attempt these techniques on systems you do not own or have explicit permission to test.

## Resources

- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [SQL Injection Cheat Sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet)
- [OWASP SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection)

## Contributing

Feel free to contribute additional writeups, corrections, or improvements. Please ensure all content follows ethical guidelines and focuses on educational value.

## License

This repository is for educational purposes. Content is based on publicly available PortSwigger Academy materials.
