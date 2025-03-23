```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface RequiredRoles {
	Roles[] values() default {};
}

```

나는 신입 개발자를 채용하는 면접관이야