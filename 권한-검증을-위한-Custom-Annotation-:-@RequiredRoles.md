```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface RequiredRoles {
	Roles[] values() default {};
}

```

