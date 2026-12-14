![Aravind Nurandayyanmath · Full-stack applications   •   Machine learning](docs/header.svg)

![Java](https://img.shields.io/badge/Java-1354a8?style=flat-square) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-076880?style=flat-square) ![React](https://img.shields.io/badge/React-623bac?style=flat-square) ![TypeScript](https://img.shields.io/badge/TypeScript-1354a8?style=flat-square) ![Python](https://img.shields.io/badge/Python-076880?style=flat-square) ![SQL](https://img.shields.io/badge/SQL-623bac?style=flat-square)

I build full-stack applications in Java and TypeScript, and explore machine learning in Python. My projects focus on questions I can test. Who can approve a payroll batch? What happens if a database write fails? Can a translation model see the next character too soon?

## Selected work

[![Payroll Approval Portal · React, Spring Boot and PostgreSQL](docs/payroll.svg)](https://github.com/aravindgn12/payroll-approval-portal/tree/253069f63dab34f265badb254fc5cb6631bffcef)

Operators submit a batch of payments. The API calculates how many distinct reviewers must approve it before the simulated account balance changes.

[Explore the code](https://github.com/aravindgn12/payroll-approval-portal/tree/253069f63dab34f265badb254fc5cb6631bffcef) · [See the interface](https://github.com/aravindgn12/payroll-approval-portal/blob/253069f63dab34f265badb254fc5cb6631bffcef/docs/preview.png) · [Read the workflow tests](https://github.com/aravindgn12/payroll-approval-portal/blob/253069f63dab34f265badb254fc5cb6631bffcef/backend/src/test/java/com/payrollbackend/WorkflowTest.java)

[![Book Catalog Manager · Angular, Express and MySQL](docs/catalog.svg)](https://github.com/aravindgn12/book-catalog-manager/tree/b0399dcf11eb37a73c146b26970162043a8dcf19)

The catalog saves a book and its subject details in one MySQL transaction. If either insert fails, both roll back. A keyword search spans titles, authors, publishers and dates.

[Explore the catalog](https://github.com/aravindgn12/book-catalog-manager/tree/b0399dcf11eb37a73c146b26970162043a8dcf19) · [See the form](https://github.com/aravindgn12/book-catalog-manager/blob/b0399dcf11eb37a73c146b26970162043a8dcf19/docs/preview.png) · [Inspect the SQL](https://github.com/aravindgn12/book-catalog-manager/blob/b0399dcf11eb37a73c146b26970162043a8dcf19/database/schema.sql)

[![Applied ML Projects · TensorFlow and PyTorch](docs/ml.svg)](https://github.com/aravindgn12/applied-ml-projects/tree/a69642218d61aac2d37a8224edb0be4a453857f2)

Two CPU examples accompany the original notebooks. One checks the output of a four-class EfficientNetB3 model. The other tests whether a Transformer’s predictions stay the same when a future target character changes.

[Image classification](https://github.com/aravindgn12/applied-ml-projects/tree/a69642218d61aac2d37a8224edb0be4a453857f2/brain-tumor-classification) · [English → Hindi translation](https://github.com/aravindgn12/applied-ml-projects/tree/a69642218d61aac2d37a8224edb0be4a453857f2/english-hindi-translation)

<details>
<summary><strong>Inside the payroll approval flow</strong></summary>

```mermaid
flowchart LR
  A[Operator] --> B[React form]
  B --> C[Spring Boot API]
  C --> D[Validate rows and set approval count]
  D --> E[(PostgreSQL)]
  F[Approver] --> G[Review and confirm]
  G --> C
  C --> H[Record decision]
  H --> E
```

A useful boundary case is an INR batch totaling exactly ₹2,500,000. The API requires three approvals. The integration test submits the payment rows and checks the calculated threshold, initial status and authenticated creator.

</details>

<details>
<summary><strong>Run a project locally</strong></summary>

- **Payroll** uses Maven, Java 17, PostgreSQL and React. The API tests use an in-memory database.
- **Catalog** uses Angular, Express and MySQL. The HTTP tests run independently of MySQL.
- **ML** uses separate Python environments. Both baseline scripts can run a synthetic check without a training dataset.

The two web apps include Docker Compose setups with disposable databases. Both run locally without a cloud account.

</details>
