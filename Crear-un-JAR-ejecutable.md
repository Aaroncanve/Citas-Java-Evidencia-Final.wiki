Opción A) IntelliJ – Artifact (rápido)

File → Project Structure → Artifacts → (+) → JAR → From modules with dependencies…

Module: tu módulo. Main Class: Main.

Deja extract to the target JAR (empaqueta dependencias).

Build → Build Artifacts… → (tu JAR) → Build.

Ejecutar:

java -jar out/artifacts/<carpeta>/<archivo>.jar