设计模式：validate
`private static Object checkNotNull(Object obj) {`
        `Validate.isTrue(obj != null, "The Object passed in should not be null.", new Object[0]);`
        `return obj;`
    `}`

`判断类是否来自super`
 `public void setUpToClass(Class<?> clazz) {`
        `if (clazz != null) {`
            `Object object = this.getObject();`
            `if (object != null && !clazz.isInstance(object)) {`
                `throw new IllegalArgumentException("Specified class is not a superclass of the object");`
            `}`
        `}`

        `this.upToClass = clazz;`
    `}`