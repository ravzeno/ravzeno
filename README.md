![RY monogram and a row-mapping illustration](./assets/profile-strip.svg)

# Ratikorn Yoochum

**Full-stack developer at Rider Insurance Broker**

I build insurance purchase flows and tools for issuing policies, mostly with Java and Spring Boot.

## Projects

### [Excel Library](https://github.com/ravzeno/excel-library)

A Java 21 library that maps XLSX columns to annotated models and streams rows using Apache POI. When an import fails validation, it can produce a copy of the uploaded workbook with the invalid cells highlighted and annotated.

[Import validation](https://github.com/ravzeno/excel-library#import-validation) · [Spring Boot example](https://github.com/ravzeno/excel-library#spring-boot-integration)

```mermaid
flowchart TD
  A["Upload XLSX"] --> B["Validate headers and rows"]
  B --> C["Return valid Java rows"]
  B -->|If cells fail validation| D["Create a marked workbook"]

  classDef valid fill:#DFF7EC,stroke:#2B7A5C,color:#123B2B;
  classDef errors fill:#FFF1DC,stroke:#A96B25,color:#58330F;
  class C valid;
  class D errors;
```

### [User Service](https://github.com/ravzeno/user-service) / [User Desk](https://github.com/ravzeno/user-desk)

A NestJS identity API and back-office app for managing users, groups, permissions, and sessions. The frontend generates API paths from the backend's OpenAPI spec.

## Experience

**Rider Insurance Broker · Full Stack Developer · 2024–present**  
Built CO-OP, an online term life insurance platform, using Spring Boot, Angular, and PostgreSQL. Worked on travel insurance purchase flows, centralized sign-in, and third-party payment integrations.

**HandyWings · Backend Developer · 2022–2024**  
Built webhooks and public APIs for third-party integrations, and contributed to the MoveMax order management system.

**Education:** B.Sc. in Information Technology, Maejo University · 2018–2022
