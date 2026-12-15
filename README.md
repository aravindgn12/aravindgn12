[![Aravind Nurandayyanmath · Full-stack applications   •   Machine learning](docs/header.svg)](https://aravindgn12.github.io/)

![Java](docs/stack/java.svg) ![Spring Boot](docs/stack/spring-boot.svg) ![React](docs/stack/react.svg) ![TypeScript](docs/stack/typescript.svg) ![Python](docs/stack/python.svg) ![SQL](docs/stack/sql.svg)

I build full-stack applications in Java and TypeScript, and explore machine learning in Python. My projects focus on questions I can test. Who can approve a payroll batch? What happens if a database write fails? Can a translation model see the next character too soon?

[![Explore my portfolio](docs/visit.svg)](https://aravindgn12.github.io/) [![Connect on LinkedIn](docs/linkedin.svg)](https://www.linkedin.com/in/aravind-nurandayyanmath)

## Selected work

[![Payroll Approval Portal · React, Spring Boot and PostgreSQL](docs/payroll.svg)](https://github.com/aravindgn12/payroll-approval-portal)

Operators submit a batch of payments. The API calculates how many distinct reviewers must approve it before the simulated account balance changes.

[**Simulate approvals**](https://aravindgn12.github.io/#demo-payroll) · [Explore the code](https://github.com/aravindgn12/payroll-approval-portal) · [See the interface](https://github.com/aravindgn12/payroll-approval-portal/blob/main/docs/preview.png) · [Read the workflow tests](https://github.com/aravindgn12/payroll-approval-portal/blob/main/backend/src/test/java/com/payrollbackend/WorkflowTest.java)

[![Book Catalog Manager · Angular, Express and MySQL](docs/catalog.svg)](https://github.com/aravindgn12/book-catalog-manager)

The catalog saves a book and its subject details in one MySQL transaction. If either insert fails, both roll back. A keyword search spans titles, authors, publishers and dates.

[**Search sample books**](https://aravindgn12.github.io/#demo-catalog) · [Explore the catalog](https://github.com/aravindgn12/book-catalog-manager) · [See the form](https://github.com/aravindgn12/book-catalog-manager/blob/main/docs/preview.png) · [Inspect the SQL](https://github.com/aravindgn12/book-catalog-manager/blob/main/database/schema.sql)

[![Applied ML Projects · TensorFlow and PyTorch](docs/ml.svg)](https://github.com/aravindgn12/applied-ml-projects)

Two CPU examples accompany the original notebooks. One checks the output of a four-class EfficientNetB3 model. The other tests whether a Transformer’s predictions stay the same when a future target character changes.

[**Explore the models**](https://aravindgn12.github.io/#demo-ml) · [Image classification](https://github.com/aravindgn12/applied-ml-projects/tree/main/brain-tumor-classification) · [English → Hindi translation](https://github.com/aravindgn12/applied-ml-projects/tree/main/english-hindi-translation)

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
