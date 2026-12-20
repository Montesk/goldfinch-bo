# Goldfinch Backoffice

A back-office (admin panel) web application for running a small online store,
built with Scala and Play Framework.

### Features

* **Products** - create, view, edit and delete products, upload product images,
  browse the catalogue as a table or as an album, with pagination
* **Warehouse** - create, edit and delete deliveries
* **Orders** - orders list
* **Settings** - interface language, color theme, starting page and per-page
  defaults for the products module, all editable from the UI

### Tech stack

Scala 2.13, Play Framework 2.8, Slick with PostgreSQL (schema managed by Play
evolutions), Twirl templates, Bootstrap 4, RequireJS.

### Requirements

* Java 11
* Scala 2.13.8

### Infrastructure up

`cd infrastructure/database`  
`docker-compose up`

### Application start

Run the application `sbt run` -> runs the application on `9000` port

### Run tests

`sbt test`
`sbt testQuick`
`sbt testOnly services.migrations.MigrationsSpec`

### Troubleshooting

#### No sources attached

Run (sbt console)

`sbt updateClassifiers`
`sbt updateSbtClassifiers`

* Might be helpful to invalidate idea indexes after that

#### Run sbt with specified java version

`sbt test --java-home "C:\Program Files\Java\jdk-11"`

#### Windows

1. Virtualization error on `docker compose up`

> Solution A
> Enable Hyper-V on Windows machine in BIOS settings. As for ASUS motherboard
> there is an Advanced -> CPU section

> Solution B
> Poweshell Administrator access -> `dism.exe /Online /Enable-Feature:Microsoft-Hyper-V /All`

> Solution C
> Poweshell Administrator access -> bcdedit /set hypervisorlaunchtype auto

### License

Released under the [MIT License](LICENSE). Copyright (c) 2022-2026 Aleksei Spirin.

Third-party components keep their own licenses: the sbt launcher bundled in `sbt-dist/`
comes from the [sbt project](https://github.com/sbt/launcher) and is licensed under
the Apache License 2.0 (see [`sbt-dist/LICENSE`](sbt-dist/LICENSE) and
[`sbt-dist/NOTICE`](sbt-dist/NOTICE)).
