# ComputerCenterShop v2 JavaFX starter

Projecte inicial d'alumnat per a RA3. Manté JavaFX com a acces visible i deixa pendents controlats en la capa ORM.

## Requisits

- JDK 25 LTS.
- Maven.
- MySQL local.
- Base de dades `computercenter_v2`.
- Scene Builder per editar FXML si cal.

## Execucio

```powershell
mvn compile
mvn javafx:run
```

La primera execucio pot mostrar missatges pendents vinculats a issues RA3. Aixo es intencionat: el backlog guia la implementacio.

La compilació no implica que la persistència ORM estigui implementada: les entitats, la factoria de sessions i el DAO es completen durant les issues. Consulta la guia de preparació de MySQL del visor: cal crear el compte local de pràctiques `ra3_alumne` amb la contrasenya didàctica indicada. Aquest compte i la contrasenya distribuïda són públics i només s'han d'utilitzar per a una base local de pràctiques. No incorporis contrasenyes reals als commits.

El fitxer `files/users.txt` només conté usuaris ficticis per al login de demostració. No són usuaris de MySQL ni credencials aptes per a un sistema real. El `.gitignore` exclou sortides de compilació i alguns fitxers locals, però no protegeix automàticament el contingut d'un fitxer versionat: no substitueixis la contrasenya didàctica de `hibernate.cfg.xml` per una contrasenya real i després la publiquis.

## Flux de treball

El professorat proporciona el repositori GitHub de treball basat en aquest starter. Clona'l localment, importa'l com a projecte Maven a Eclipse i treballa una issue cada vegada. Després de cada canvi o validació, fes `commit` i `push`, anota la prova local al `README.md` del teu repositori i actualitza l'estat de la issue. Si una prova integrada depèn d'una issue posterior, deixa-la indicada com a pendent i executa-la després. A les issues de validació pots registrar la prova al README sense forçar un canvi de codi.

## RA3-ISSUE-01 - Preparar l'entorn ORM i MySQL

- Projecte importat a Eclipse amb Maven i JDK 25 LTS.
- Revisat el pom.xml i les dependències de Hibernate i MySQL.
- MySQL 8.0.46 en funcionament al port 3306 (servei MySQL80).
- Base de dades computercenter_v2 creada i accés verificat amb ra3_alumne.
- Revisat el fitxer db/mysql_schema.sql.

Resultats de les proves:
Get-Service -Name 'MySQL*': Running (MySQL80)
SELECT DATABASE(): computercenter_v2
mvn compile: BUILD SUCCESS

La configuració inicial i la compilació són correctes. La prova de persistència amb Hibernate queda pendent de les següents issues.

## RA3-ISSUE-02 - Validar la configuració de Hibernate

Hem revisat el fitxer `hibernate.cfg.xml` i hem comprovat:

- Driver: `com.mysql.cj.jdbc.Driver`.
- Base de dades: `computercenter_v2`.
- Servidor: `localhost`, port `3306`.
- Usuari: `ra3_alumne`.
- Contrasenya: la indicada a la guia del professor.
- Dialecte: `MySQL8Dialect`.
- `hbm2ddl.auto`: `update`.

La configuració coincideix amb l'entorn MySQL preparat
a la issue 01.

La connexió a MySQL funciona correctament.

## RA3-ISSUE-03 - Registrar entitats ORM

Hem afegit els mappings de les entitats següents
al fitxer `hibernate.cfg.xml`:

- Product
- ProductHistory
- Client
- Employee
- Sale

Hem executat `mvn compile` amb Java 25 i Maven 3.10.3.

Resultat: BUILD SUCCESS.

La compilació és correcta.

## RA3-ISSUE-04 - Completar anotacions de Product

Hem completat les anotacions ORM de la classe `Product`.

Hem configurat la taula, l'identificador, les columnes
i el mapatge de l'objecte `Amount`.

El preu públic és transitori perquè es calcula a partir
del preu majorista.

Hem executat `mvn compile`.

Resultat: BUILD SUCCESS.

## Issues vinculats al codi pendent

| Issue | Fitxer principal |
| --- | --- |
| RA3-ISSUE-02 | `src/main/resources/hibernate.cfg.xml` |
| RA3-ISSUE-03 | `src/main/resources/hibernate.cfg.xml` |
| RA3-ISSUE-04 | `src/model/Product.java` |
| RA3-ISSUE-05 | `src/model/ProductHistory.java` |
| RA3-ISSUE-06 | `src/dao/hibernate/HibernateUtil.java` i inicialització del DAO |
| RA3-ISSUE-07 | `src/dao/hibernate/ProductDaoImplHibernate.java` |
| RA3-ISSUE-08 | `src/dao/hibernate/ProductDaoImplHibernate.java` |
| RA3-ISSUE-09 | `src/dao/hibernate/ProductDaoImplHibernate.java` |
| RA3-ISSUE-10 | `src/dao/hibernate/ProductDaoImplHibernate.java` |
| RA3-ISSUE-11 | `src/dao/hibernate/ProductDaoImplHibernate.java` |
| RA3-ISSUE-12 | `src/main/Ra3ObjectStateDemo.java` |
| RA3-ISSUE-13 | `src/dao/hibernate/ProductDaoImplHibernate.java` |

## Decisions

- La UI JavaFX no conte logica Hibernate.
- El codi pendent esta a configuracio, entitats, utilitat de sessions i DAO ORM.
- El projecte complet és una referència docent, no el punt de partida de l'alumnat.
- El sidecar RA3 declara aquest starter com a punt de partida del repositori de treball.

## Fora d'abast

No substituir Hibernate per JDBC, ObjectDB, MongoDB, fitxers ni serveis externs.
