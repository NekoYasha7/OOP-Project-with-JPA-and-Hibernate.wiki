<h1>How to configure persistence.xml? </h1>

## Contents
**Page Content:** <br>
   ↳[Contents](https://github.com/NekoYasha7/OOP-Project-with-JPA-and-Hibernate/wiki/_new#contents) <br>
   ↳[What is persistence.xml?](https://github.com/NekoYasha7/OOP-Project-with-JPA-and-Hibernate/wiki/_new#what-is-persistencexml) <br>
   ↳[Sample code.](https://github.com/NekoYasha7/OOP-Project-with-JPA-and-Hibernate/wiki/_new#sample-code)<br>


## What is persistence.xml?
<div style="align: center"><img src="https://user-images.githubusercontent.com/123518676/230444089-803fb8db-c464-466f-8781-bb1091f08c35.png" height="80" width="80" /> </div>

   A persistent.xml file is a file used for storing data in a structured format that can be easily accessed and modified by computer programs. This type of file is often used to store configuration settings or other types of data that need to be saved and accessed across multiple sessions or instances of a program.

   One of the primary benefits of using a persistent.xml file is that it provides a consistent and reliable way to store and access data. This can help ensure that programs operate correctly and efficiently, even when running on different computers or with different versions of software.

   In addition, a persistent.xml file can be easily edited using a variety of text editors or other software tools, making it a flexible and versatile way to manage data across a wide range of applications and use cases. Overall, a persistent.xml file is a powerful and useful tool for managing data in a structured and organized way, and is an important part of many modern software applications.

*The persistence.xml file is created within the following folder hierarchy: **src/main/resources/META-INF**

![image](https://user-images.githubusercontent.com/123518676/230445143-61aafe1d-517a-40ab-8db7-d0a601497117.png)

## Sample code:

```xml
<!-- @Author: https://github.com/NekoYasha7/ -->
<persistence xmlns="http://java.sun.com/xml/ns/persistence"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="http://java.sun.com/xml/ns/persistence http://java.sun.com/xml/ns/persistence/persistence_2_0.xsd"
             version="2.0">

    <persistence-unit name="YOUR_PU" transaction-type="RESOURCE_LOCAL">

        <provider>org.hibernate.jpa.HibernatePersistenceProvider</provider>

        <class>com.yourcompany.yourproject.model.YourClass</class>

        <properties>
            <property name="javax.persistence.jdbc.driver" value="com.mysql.cj.jdbc.Driver" />
            <property name="javax.persistence.jdbc.url" value="jdbc:mysql://localhost:3306/YOUR_DATABASE" />
            <property name="javax.persistence.jdbc.user" value="YOUR_USER" />
            <property name="javax.persistence.jdbc.password" value="YOUR_PASSWORD" />

            <property name="hibernate.dialect" value="org.hibernate.dialect.MySQLDialect" />
            <property name="hibernate.show_sql" value="true" />
            <property name="hibernate.hbm2ddl.auto" value="update" />
        </properties>

    </persistence-unit>

</persistence>
```

### About the blocks:
> 1. **"persistence-unit" block:** This block defines a persistence unit, which is a collection of entity classes and their associated configuration settings. The "name" attribute specifies the name of the persistence unit, and the "transaction-type" attribute specifies the type of transaction management to be used.

> 2. **"provider" block:** This block specifies the persistence provider to be used, which is the software component responsible for managing the persistence of entities in the database. In this example, the provider is Hibernate.

> 3. **"class" block:** This block specifies the entity class that will be managed by the persistence unit. In this example, the entity class is "YourClass".

> 4. **"properties" block:** This block defines a set of properties that are used to configure the persistence unit and the underlying database. The properties include the database connection details (driver, URL, user, and password), as well as Hibernate-specific settings such as the dialect, the SQL logging level, and the schema generation strategy.