# Spring_Notes

#  Dependency Injection in Spring
<img width="1198" height="543" alt="image" src="https://github.com/user-attachments/assets/0b694c74-3bb2-4e69-a202-e61dc72881f0" />

## What is Dependency Injection (DI)?

* **Dependency Injection (DI)** is a design pattern where an external system provides the dependencies required by a class.
* In **Spring Framework**, the **IoC (Inversion of Control) container** manages object creation and injection.

###  Benefits of DI

* Removes **tight coupling** between classes.
* Makes code **flexible**, **reusable**, and **testable**.
* Easy to switch implementations (e.g., AirtelSim → JioSim) without modifying the `Mobile` class.

---

## Types of Dependency Injection

1. **Constructor Injection** → Dependencies are injected via constructor.
2. **Setter Injection** → Dependencies are injected via setter methods.
3. **Field Injection** (using `@Autowired` directly on fields, but not recommended).

---

##  Example without Spring (Plain Java)

```java
interface Sim {
    void call();
}

class AirtelSim implements Sim {
    public void call() {
        System.out.println("Calling using Airtel SIM...");
    }
}

class JioSim implements Sim {
    public void call() {
        System.out.println("Calling using Jio SIM...");
    }
}

class Mobile {
    private Sim sim;

    // Constructor Injection
    public Mobile(Sim sim) {
        this.sim = sim;
    }

    // Setter Injection
    public void setSim(Sim sim) {
        this.sim = sim;
    }

    public void makeCall() {
        sim.call();
    }
}

public class TestDI {
    public static void main(String[] args) {
        // Constructor Injection
        Mobile mobile1 = new Mobile(new AirtelSim());
        mobile1.makeCall();

        // Setter Injection
        Mobile mobile2 = new Mobile(null);
        mobile2.setSim(new JioSim());
        mobile2.makeCall();
    }
}
```

---

##  Example with Spring (XML Configuration)

**beans.xml**

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans 
                           http://www.springframework.org/schema/beans/spring-beans.xsd">

    <!-- Define SIM beans -->
    <bean id="airtelSim" class="com.example.AirtelSim"/>
    <bean id="jioSim" class="com.example.JioSim"/>

    <!-- Constructor Injection -->
    <bean id="mobile1" class="com.example.Mobile">
        <constructor-arg ref="airtelSim"/>
    </bean>

    <!-- Setter Injection -->
    <bean id="mobile2" class="com.example.Mobile">
        <property name="sim" ref="jioSim"/>
    </bean>
</beans>
```

**Java Code**

```java
ApplicationContext context = new ClassPathXmlApplicationContext("beans.xml");

Mobile mobile1 = (Mobile) context.getBean("mobile1");
mobile1.makeCall();

Mobile mobile2 = (Mobile) context.getBean("mobile2");
mobile2.makeCall();
```

---

## Example with Spring Annotations

```java
@Component
class AirtelSim implements Sim {
    public void call() {
        System.out.println("Calling using Airtel SIM...");
    }
}

@Component
class JioSim implements Sim {
    public void call() {
        System.out.println("Calling using Jio SIM...");
    }
}

@Component
class Mobile {
    private Sim sim;

    // Constructor Injection
    @Autowired
    public Mobile(Sim sim) {
        this.sim = sim;
    }

    public void makeCall() {
        sim.call();
    }
}

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        ApplicationContext context = SpringApplication.run(DemoApplication.class, args);
        Mobile mobile = context.getBean(Mobile.class);
        mobile.makeCall();
    }
}
```

---
<img width="492" height="317" alt="image" src="https://github.com/user-attachments/assets/7dfd7f5d-d105-4c44-9386-2da65ffa6a88" />


