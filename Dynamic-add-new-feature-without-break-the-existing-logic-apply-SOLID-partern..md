* Define handler interface
```java
public interface DataAccessHandler {

    /**
     * 是否支持处理此配置
     *
     * @param access 控制配置
     * @return 是否支持
     */
    boolean isSupport(DataAccessConfig access);

    /**
     * 执行处理,返回处理结果
     *
     * @param access  控制配置
     * @param context 参数上下文
     * @return 处理结果
     */
    boolean handle(DataAccessConfig access, AuthorizingContext context);
}
```
* Implement handler interface

```java
public class DimensionDataAccessHandler implements DataAccessHandler {
    @Override
    public boolean isSupport(DataAccessConfig access) {
        return access instanceof DimensionDataAccessConfig;
    }

    @Override
    public boolean handle(DataAccessConfig access, AuthorizingContext context) {
        DimensionDataAccessConfig config = ((DimensionDataAccessConfig) access);
        DataAccessHandlerContext requestContext = DataAccessHandlerContext.of(context, config.getScopeType());
        if (!checkSupported(config, requestContext)) {
            return false;
        }
        switch (access.getAction()) {
            case Permission.ACTION_QUERY:
            case Permission.ACTION_GET:
                return doHandleQuery(config, requestContext);
            case Permission.ACTION_ADD:
            case Permission.ACTION_SAVE:
            case Permission.ACTION_UPDATE:
                return doHandleUpdate(config, requestContext);
            case Permission.ACTION_DELETE:
                return doHandleDelete(config, requestContext);
            default:
                if (log.isDebugEnabled()) {
                    log.debug("data access [{}] not support for {}", config.getType().getId(), access.getAction());
                }
                return true;
        }

    }
...

```
* Create `DefaultController` class as a guid to specify which handler will be take responsibility to handle the input 

```java
public final class DefaultDataAccessController implements DataAccessController {

    private DataAccessController parent;

    private List<DataAccessHandler> handlers = new LinkedList<>();

    public DefaultDataAccessController() {
        this(null);
    }

    public DefaultDataAccessController(DataAccessController parent) {
        if (parent == this) {
            throw new UnsupportedOperationException();
        }
        this.parent = parent;
                addHandler(new FieldFilterDataAccessHandler())
                .addHandler(new DimensionDataAccessHandler());
    }

    @Override
    public boolean doAccess(DataAccessConfig access, AuthorizingContext context) {
        if (parent != null) {
            parent.doAccess(access, context);
        }
        return handlers.stream()
                .filter(handler -> handler.isSupport(access))
                .allMatch(handler -> handler.handle(access, context));
    }

    public DefaultDataAccessController addHandler(DataAccessHandler handler) {
        handlers.add(handler);
        return this;
    }

    public void setHandlers(List<DataAccessHandler> handlers) {
        this.handlers = handlers;
    }

    public List<DataAccessHandler> getHandlers() {
        return handlers;
    }
}
```
* Create bean for `DefaultDataAccessController` and dynamic add new custom handler by implement `BeanPostProcessor`
```java
@Configuration
@EnableConfigurationProperties(EmbedAuthenticationProperties.class)
public class AuthorizingHandlerAutoConfiguration {

    @Bean
    public DefaultDataAccessController dataAccessController() {
        return new DefaultDataAccessController();
    }
```

```java
 @Configuration
    public static class DataAccessHandlerProcessor implements BeanPostProcessor {

        @Autowired
        private DefaultDataAccessController defaultDataAccessController;

        @Override
        public Object postProcessBeforeInitialization(Object bean, String beanName) {
            return bean;
        }

        @Override
        public Object postProcessAfterInitialization(Object bean, String beanName) {
            if (bean instanceof DataAccessHandler) {
                defaultDataAccessController.addHandler(((DataAccessHandler) bean));
            }
            return bean;
        }
    }
```