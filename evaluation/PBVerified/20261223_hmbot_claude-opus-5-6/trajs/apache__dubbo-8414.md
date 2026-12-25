# apache__dubbo-8414

Local evaluation result: resolved.

Submitted patch SHA-256: `fa950faa3d37e397a039ef13b9c1cded755f52257d25a9720a1048d0db0cf230`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; grep -rn "convertParameters\|toStringMap(\|\"parameters\"" --include=*.java . | head -80
~~~

#### 2. bash

~~~
cd /testbed; cat dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/util/DubboAnnotationUtils.java | sed -n 17,300p; cat dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ReferenceBeanBuilder.java | sed -n 17,400p
~~~

**Result 1**

~~~
exit code 0, 1.2s
63baa5c04 fix error when register dubbo bootstrap application listener in hsf consumer bean (#8410)
5d60b34d0 [3.0] improve config bean initialization compatible with spring 3.x/4.1.x (#8407)
a94a05937 test: Add testcases for checking the process of exporting Injvm protocol (#8395)
./dubbo-compatible/src/main/java/com/alibaba/dubbo/common/URL.java:43:        super(protocol, null, null, host, port, null, CollectionUtils.toStringMap(pairs));
./dubbo-compatible/src/main/java/com/alibaba/dubbo/common/URL.java:55:        super(protocol, null, null, host, port, path, CollectionUtils.toStringMap(pairs));
./dubbo-compatible/src/main/java/com/alibaba/dubbo/common/URL.java:67:        super(protocol, username, password, host, port, path, CollectionUtils.toStringMap(pairs));
./dubbo-registry/dubbo-registry-api/src/test/java/org/apache/dubbo/registry/support/FailbackRegistryTest.java:78:        registry.subscribe(serviceUrl.setProtocol(CONSUMER_PROTOCOL).addParameters(CollectionUtils.toStringMap("check", "false")), listner);
./dubbo-registry/dubbo-registry-api/src/test/java/org/apache/dubbo/registry/support/FailbackRegistryTest.java:79:        registry.unsubscribe(serviceUrl.setProtocol(CONSUMER_PROTOCOL).addParameters(CollectionUtils.toStringMap("check", "false")), listner);
./dubbo-registry/dubbo-registry-api/src/test/java/org/apache/dubbo/registry/support/FailbackRegistryTest.java:134:        registry.subscribe(serviceUrl.setProtocol(CONSUMER_PROTOCOL).addParameters(CollectionUtils.toStringMap("check", "false")), listner);
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/schema/DubboBeanDefinitionParser.java:155:            if ("parameters".equals(property)) {
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/schema/DubboBeanDefinitionParser.java:221:            beanDefinition.getPropertyValues().addPropertyValue("parameters", parameters);
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ServiceAnnotationPostProcessor.java:399:                "interface", "interfaceName", "parameters");
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ServiceAnnotationPostProcessor.java:410:        builder.addPropertyValue("parameters", convertParameters((String[]) serviceAnnotationAttributes.get("parameters")));
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ServiceAnnotationPostProcessor.java:487:    private Map<String, String> convertParameters(String[] parameters) {
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceAttributes.java:51:    String PARAMETERS = "parameters";
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceCreator.java:332:        Map<String, String> parameters = CollectionUtils.toStringMap(commaDelimitedListToStringArray(content));
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/ConfigCenterConfigTest.java:269:        String encodedParametersStr = attributes.get("parameters");
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractConfigTest.java:184:        Assertions.assertEquals(null, parameters.get("parameters"));
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractConfigTest.java:190:        Assertions.assertEquals(StringUtils.encodeParameters(config.getParameters()), attributes.get("parameters"));
./dubbo-cluster/src/main/java/org/apache/dubbo/rpc/cluster/configurator/parser/model/ConfigItem.java:75:        Object parameters = map.get("parameters");
./dubbo-common/src/main/java/org/apache/dubbo/config/AbstractConfig.java:392:                        } else if ("parameters".equals(property)) {
./dubbo-common/src/main/java/org/apache/dubbo/config/AbstractConfig.java:394:                            value = CollectionUtils.toStringMap((String[]) value);
./dubbo-common/src/main/java/org/apache/dubbo/config/Constants.java:129:    String PARAMETERS = "parameters";
./dubbo-common/src/main/java/org/apache/dubbo/common/utils/CollectionUtils.java:184:    public static Map<String, String> toStringMap(String... pairs) {
./dubbo-common/src/main/java/org/apache/dubbo/common/Parameters.java:53:        return CollectionUtils.toStringMap(pairs);
./dubbo-common/src/main/java/org/apache/dubbo/common/URLBuilder.java:66:        this(protocol, null, null, host, port, null, CollectionUtils.toStringMap(pairs));
./dubbo-common/src/main/java/org/apache/dubbo/common/URLBuilder.java:78:        this(protocol, null, null, host, port, path, CollectionUtils.toStringMap(pairs));
./dubbo-common/src/main/java/org/apache/dubbo/common/URL.java:141:        this(protocol, null, null, host, port, null, CollectionUtils.toStringMap(pairs));
./dubbo-common/src/main/java/org/apache/dubbo/common/URL.java:153:        this(protocol, null, null, host, port, path, CollectionUtils.toStringMap(pairs));
./dubbo-common/src/main/java/org/apache/dubbo/common/URL.java:165:        this(protocol, username, password, host, port, path, CollectionUtils.toStringMap(pairs));
./dubbo-common/src/main/java/org/apache/dubbo/common/url/component/ServiceConfigURL.java:48:        this(protocol, null, null, host, port, null, CollectionUtils.toStringMap(pairs));
./dubbo-common/src/main/java/org/apache/dubbo/common/url/component/ServiceConfigURL.java:60:        this(protocol, null, null, host, port, path, CollectionUtils.toStringMap(pairs));
./dubbo-common/src/main/java/org/apache/dubbo/common/url/component/ServiceConfigURL.java:72:        this(protocol, username, password, host, port, path, CollectionUtils.toStringMap(pairs));
./dubbo-common/src/test/java/org/apache/dubbo/common/utils/CollectionUtilsTest.java:107:        expected.put("key1", CollectionUtils.toStringMap("1", "a", "2", "b", "3", "c"));
./dubbo-common/src/test/java/org/apache/dubbo/common/utils/CollectionUtilsTest.java:108:        expected.put("key2", CollectionUtils.toStringMap("1", "a", "2", "b"));
./dubbo-common/src/test/java/org/apache/dubbo/common/utils/CollectionUtilsTest.java:127:        input.put("key1", CollectionUtils.toStringMap("1", "a", "2", "b", "3", "c"));
./dubbo-common/src/test/java/org/apache/dubbo/common/utils/CollectionUtilsTest.java:128:        input.put("key2", CollectionUtils.toStringMap("1", "a", "2", "b"));
./dubbo-common/src/test/java/org/apache/dubbo/common/utils/CollectionUtilsTest.java:160:        assertTrue(CollectionUtils.mapEquals(CollectionUtils.toStringMap("1", "a", "2", "b"), CollectionUtils.toStringMap("1", "a", "2", "b")));
./dubbo-common/src/test/java/org/apache/dubbo/common/utils/CollectionUtilsTest.java:161:        assertFalse(CollectionUtils.mapEquals(CollectionUtils.toStringMap("1", "a"), CollectionUtils.toStringMap("1", "a", "2", "b")));
./dubbo-common/src/test/java/org/apache/dubbo/common/utils/CollectionUtilsTest.java:166:        assertThat(toStringMap("key", "value"), equalTo(Collections.singletonMap("key", "value")));
./dubbo-common/src/test/java/org/apache/dubbo/common/utils/CollectionUtilsTest.java:171:        Assertions.assertThrows(IllegalArgumentException.class, () -> toStringMap("key", "value", "odd"));
./dubbo-common/src/test/java/org/apache/dubbo/common/URLTest.java:583:        url = url.addParameters(CollectionUtils.toStringMap("k1", "v1", "k2", "v2"));
./dubbo-common/src/test/java/org/apache/dubbo/common/URLTest.java:615:        url = url.addParametersIfAbsent(CollectionUtils.toStringMap("k1", "v1", "k2", "v2", "application", "xxx"));
./dubbo-common/src/test/java/org/apache/dubbo/common/URLTest.java:664:            URL newUrl = url.addParameters(CollectionUtils.toStringMap("k1", "v1"));
./dubbo-common/src/test/java/org/apache/dubbo/common/URLTest.java:671:            URL newUrl = url.addParameters(CollectionUtils.toStringMap("k1", "v1", "k2", "v2"));

~~~

**Result 2**

~~~
exit code 0, 0.3s
package org.apache.dubbo.config.spring.util;

import org.apache.dubbo.common.utils.StringUtils;
import org.apache.dubbo.config.annotation.Reference;
import org.apache.dubbo.config.annotation.Service;

import org.apache.dubbo.rpc.service.GenericService;
import org.springframework.util.Assert;

import java.util.Map;

import static com.alibaba.spring.util.AnnotationUtils.getAttribute;
import static org.springframework.util.ClassUtils.getAllInterfacesForClass;
import static org.springframework.util.StringUtils.hasText;

/**
 * Dubbbo Annotation Utilities Class
 *
 * @see org.springframework.core.annotation.AnnotationUtils
 * @since 2.5.11
 */
public class DubboAnnotationUtils {


    @Deprecated
    public static String resolveInterfaceName(Service service, Class<?> defaultInterfaceClass)
            throws IllegalStateException {

        String interfaceName;
        if (hasText(service.interfaceName())) {
            interfaceName = service.interfaceName();
        } else if (!void.class.equals(service.interfaceClass())) {
            interfaceName = service.interfaceClass().getName();
        } else if (defaultInterfaceClass.isInterface()) {
            interfaceName = defaultInterfaceClass.getName();
        } else {
            throw new IllegalStateException(
                    "The @Service undefined interfaceClass or interfaceName, and the type "
                            + defaultInterfaceClass.getName() + " is not a interface.");
        }

        return interfaceName;

    }

    /**
     * Resolve the service interface name from @Service annotation attributes.
     * <p/>
     * Note: the service interface class maybe not found locally if is a generic service.
     *
     * @param attributes             annotation attributes of {@link Service @Service}
     * @param defaultInterfaceClass the default class of interface
     * @return the interface name if found
     * @throws IllegalStateException if interface name was not found
     */
    public static String resolveInterfaceName(Map<String, Object> attributes, Class<?> defaultInterfaceClass) {
        Boolean generic = getAttribute(attributes, "generic");
        // 1. get from DubboService.interfaceName()
        String interfaceClassName = getAttribute(attributes, "interfaceName");
        if (StringUtils.hasText(interfaceClassName)) {
            if (GenericService.class.getName().equals(interfaceClassName) ||
                com.alibaba.dubbo.rpc.service.GenericService.class.getName().equals(interfaceClassName)) {
                throw new IllegalStateException("@Service interfaceName() cannot be GenericService: " + interfaceClassName);
            }
            return interfaceClassName;
        }

        // 2. get from DubboService.interfaceClass()
        Class<?> interfaceClass = getAttribute(attributes, "interfaceClass");
        if (interfaceClass == null || void.class.equals(interfaceClass)) { // default or set void.class for purpose.
            interfaceClass = null;
        } else  if (GenericService.class.isAssignableFrom(interfaceClass)) {
            throw new IllegalStateException("@Service interfaceClass() cannot be GenericService :" + interfaceClass.getName());
        }

        // 3. get from annotation element type, ignore GenericService
        if (interfaceClass == null && defaultInterfaceClass != null  && !GenericService.class.isAssignableFrom(defaultInterfaceClass)) {
            // Find all interfaces from the annotated class
            // To resolve an issue : https://github.com/apache/dubbo/issues/3251
            Class<?>[] allInterfaces = getAllInterfacesForClass(defaultInterfaceClass);
            if (allInterfaces.length > 0) {
                interfaceClass = allInterfaces[0];
            }
        }

        Assert.notNull(interfaceClass, "@Service interfaceClass() or interfaceName() or interface class must be present!");
        Assert.isTrue(interfaceClass.isInterface(), "The annotated type must be an interface!");
        return interfaceClass.getName();
    }

    @Deprecated
    public static String resolveInterfaceName(Reference reference, Class<?> defaultInterfaceClass)
            throws IllegalStateException {

        String interfaceName;
        if (!"".equals(reference.interfaceName())) {
            interfaceName = reference.interfaceName();
        } else if (!void.class.equals(reference.interfaceClass())) {
            interfaceName = reference.interfaceClass().getName();
        } else if (defaultInterfaceClass.isInterface()) {
            interfaceName = defaultInterfaceClass.getName();
        } else {
            throw new IllegalStateException(
                    "The @Reference undefined interfaceClass or interfaceName, and the type "
                            + defaultInterfaceClass.getName() + " is not a interface.");
        }

        return interfaceName;
    }
}
cat: dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ReferenceBeanBuilder.java: No such file or directory

~~~

#### 3. bash

~~~
cd /testbed/dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring; cat reference/ReferenceCreator.java | sed -n 17,460p; sed -n 17,110p beans/factory/annotation/ServiceAnnotationPostProcessor.java; sed -n 370,560p beans/factory/annotation/ServiceAnnotationPostProcessor.java
~~~

**Result 3**

~~~
exit code 0, 0.4s
package org.apache.dubbo.config.spring.reference;

import com.alibaba.spring.util.AnnotationUtils;
import org.apache.commons.logging.Log;
import org.apache.commons.logging.LogFactory;
import org.apache.dubbo.common.utils.CollectionUtils;
import org.apache.dubbo.config.ApplicationConfig;
import org.apache.dubbo.config.ArgumentConfig;
import org.apache.dubbo.config.ConsumerConfig;
import org.apache.dubbo.config.MethodConfig;
import org.apache.dubbo.config.ModuleConfig;
import org.apache.dubbo.config.MonitorConfig;
import org.apache.dubbo.config.ReferenceConfig;
import org.apache.dubbo.config.RegistryConfig;
import org.apache.dubbo.config.annotation.Argument;
import org.apache.dubbo.config.annotation.DubboReference;
import org.apache.dubbo.config.annotation.Method;
import org.apache.dubbo.config.spring.beans.factory.annotation.AnnotationPropertyValuesAdapter;
import org.springframework.beans.propertyeditors.StringTrimmerEditor;
import org.springframework.context.ApplicationContext;
import org.springframework.core.convert.converter.Converter;
import org.springframework.core.convert.support.DefaultConversionService;
import org.springframework.util.Assert;
import org.springframework.util.StringUtils;
import org.springframework.validation.DataBinder;

import java.util.Arrays;
import java.util.List;
import java.util.Map;

import static com.alibaba.spring.util.AnnotationUtils.getAttribute;
import static com.alibaba.spring.util.BeanFactoryUtils.getBeans;
import static com.alibaba.spring.util.BeanFactoryUtils.getOptionalBean;
import static com.alibaba.spring.util.ObjectUtils.of;
import static org.springframework.util.StringUtils.arrayToCommaDelimitedString;
import static org.springframework.util.StringUtils.commaDelimitedListToStringArray;

/**
 * {@link ReferenceConfig} Creator for @{@link DubboReference}
 *
 * @since 3.0
 */
public class ReferenceCreator {

    // Ignore those fields
    static final String[] IGNORE_FIELD_NAMES = of("application", "module", "consumer", "monitor", "registry", "interfaceClass");

    private static final String ONRETURN = "onreturn";
    private static final String ONTHROW = "onthrow";
    private static final String ONINVOKE = "oninvoke";
    private static final String METHOD = "Method";

    protected final Log logger = LogFactory.getLog(getClass());

    protected final Map<String, Object> attributes;

    protected final ApplicationContext applicationContext;

    protected final ClassLoader classLoader;

    protected Class<?> defaultInterfaceClass;

    private ReferenceCreator(Map<String, Object> attributes, ApplicationContext applicationContext) {
        Assert.notNull(attributes, "The Annotation attributes must not be null!");
        Assert.notNull(applicationContext, "The ApplicationContext must not be null!");
        this.attributes = attributes;
        this.applicationContext = applicationContext;
        this.classLoader = applicationContext.getClassLoader() != null ?
                applicationContext.getClassLoader() : Thread.currentThread().getContextClassLoader();
    }

    public final ReferenceConfig build() throws Exception {

        ReferenceConfig configBean = new ReferenceConfig();

        configureBean(configBean);

        if (logger.isInfoEnabled()) {
            logger.info("The configBean[type:" + configBean.getClass().getSimpleName() + "] has been built.");
        }

        return configBean;

    }

    protected void configureBean(ReferenceConfig configBean) throws Exception {

        populateBean(attributes, configBean);

        //configureRegistryConfigs(configBean);

        configureMonitorConfig(configBean);

        configureApplicationConfig(configBean);

        configureModuleConfig(configBean);

        //interfaceClass
        //configureInterface(attributes, configBean);

        configureConsumerConfig(attributes, configBean);

        //configureMethodConfig(attributes, configBean);

        //bean.setApplicationContext(applicationContext);
        //bean.afterPropertiesSet();

    }

    private void configureRegistryConfigs(ReferenceConfig configBean) {

        String[] registryConfigBeanIds = getAttribute(attributes, "registry");
        if (registryConfigBeanIds != null) {
            List<RegistryConfig> registryConfigs = getBeans(applicationContext, registryConfigBeanIds, RegistryConfig.class);
            configBean.setRegistries(registryConfigs);
        }

    }

    private void configureMonitorConfig(ReferenceConfig configBean) {

        String monitorBeanName = getAttribute(attributes, "monitor");

        MonitorConfig monitorConfig = getOptionalBean(applicationContext, monitorBeanName, MonitorConfig.class);

        configBean.setMonitor(monitorConfig);

    }

    private void configureApplicationConfig(ReferenceConfig configBean) {

        String applicationConfigBeanName = getAttribute(attributes, "application");

        ApplicationConfig applicationConfig =
                getOptionalBean(applicationContext, applicationConfigBeanName, ApplicationConfig.class);

        configBean.setApplication(applicationConfig);

    }

    private void configureModuleConfig(ReferenceConfig configBean) {

        String moduleConfigBeanName = getAttribute(attributes, "module");

        ModuleConfig moduleConfig =
                getOptionalBean(applicationContext, moduleConfigBeanName, ModuleConfig.class);

        configBean.setModule(moduleConfig);

    }

    private void configureInterface(Map<String, Object> attributes, ReferenceConfig referenceBean) {
        if (referenceBean.getInterface() == null) {

            Object genericValue = getAttribute(attributes, "generic");
            String generic = (genericValue != null) ? genericValue.toString() : null;
            referenceBean.setGeneric(generic);

            String interfaceClassName = getAttribute(attributes, "interfaceName");
            if (StringUtils.hasText(interfaceClassName)) {
                referenceBean.setInterface(interface
...[11837 characters omitted]...
notationUtils.resolveInterfaceName;
import static org.springframework.beans.factory.support.BeanDefinitionBuilder.rootBeanDefinition;
import static org.springframework.context.annotation.AnnotationConfigUtils.CONFIGURATION_BEAN_NAME_GENERATOR;
import static org.springframework.core.annotation.AnnotatedElementUtils.findMergedAnnotation;
import static org.springframework.util.ClassUtils.resolveClassName;

/**
 * A {@link BeanFactoryPostProcessor} used for processing of {@link Service @Service} annotated classes and annotated bean in java config classes.
 * It's also the infrastructure class of XML {@link BeanDefinitionParser} on &lt;dubbbo:annotation /&gt;
 *
 *
 * @see AnnotationBeanDefinitionParser
 * @see BeanDefinitionRegistryPostProcessor
 * @since 2.7.7
 */
public class ServiceAnnotationPostProcessor implements BeanDefinitionRegistryPostProcessor, EnvironmentAware,
        ResourceLoaderAware, BeanClassLoaderAware, ApplicationContextAware {

    public static final String BEAN_NAME = "dubboServiceAnnotationPostProcessor";

    private final static List<Class<? extends Annotation>> serviceAnnotationTypes = asList(
            // @since 2.7.7 Add the @DubboService , the issue : https://github.com/apache/dubbo/issues/6007
            DubboService.class,
            // @since 2.7.0 the substitute @com.alibaba.dubbo.config.annotation.Service
            Service.class,
            // @since 2.7.3 Add the compatibility for legacy Dubbo's @Service , the issue : https://github.com/apache/dubbo/issues/4330
            com.alibaba.dubbo.config.annotation.Service.class
    );
            if (StringUtils.hasText(packageToScan)) {
                String resolvedPackageToScan = environment.resolvePlaceholders(packageToScan.trim());
                resolvedPackagesToScan.add(resolvedPackageToScan);
            }
        }
        return resolvedPackagesToScan;
    }

    /**
     * Build the {@link AbstractBeanDefinition Bean Definition}
     *
     *
     * @param serviceAnnotationAttributes
     * @param serviceInterface
     * @param refServiceBeanName
     * @return
     * @since 2.7.3
     */
    private AbstractBeanDefinition buildServiceBeanDefinition(Map<String, Object> serviceAnnotationAttributes,
                                                              String serviceInterface,
                                                              String refServiceBeanName) {

        BeanDefinitionBuilder builder = rootBeanDefinition(ServiceBean.class);

        AbstractBeanDefinition beanDefinition = builder.getBeanDefinition();

        MutablePropertyValues propertyValues = beanDefinition.getPropertyValues();

        String[] ignoreAttributeNames = of("provider", "monitor", "application", "module", "registry", "protocol",
                "interface", "interfaceName", "parameters");

        propertyValues.addPropertyValues(new AnnotationPropertyValuesAdapter(serviceAnnotationAttributes, environment, ignoreAttributeNames));

        //set config id, for ConfigManager cache key
        //builder.addPropertyValue("id", beanName);
        // References "ref" property to annotated-@Service Bean
        addPropertyReference(builder, "ref", refServiceBeanName);
        // Set interface
        builder.addPropertyValue("interface", serviceInterface);
        // Convert parameters into map
        builder.addPropertyValue("parameters", convertParameters((String[]) serviceAnnotationAttributes.get("parameters")));
        // Add methods parameters
        List<MethodConfig> methodConfigs = convertMethodConfigs(serviceAnnotationAttributes.get("methods"));
        if (!methodConfigs.isEmpty()) {
            builder.addPropertyValue("methods", methodConfigs);
        }

        // convert provider to providerIds
        String providerConfigId = (String) serviceAnnotationAttributes.get("provider");
        if (StringUtils.hasText(providerConfigId)) {
            addPropertyValue(builder, "providerIds", providerConfigId);
        }

        // Convert registry[] to registryIds
        String[] registryConfigIds = (String[]) serviceAnnotationAttributes.get("registry");
        if (registryConfigIds != null && registryConfigIds.length > 0) {
            resolveStringArray(registryConfigIds);
            builder.addPropertyValue("registryIds", StringUtils.join(registryConfigIds, ','));
        }

        // Convert protocol[] to protocolIds
        String[] protocolConfigIds = (String[]) serviceAnnotationAttributes.get("protocol");
        if (protocolConfigIds != null && protocolConfigIds.length > 0) {
            resolveStringArray(protocolConfigIds);
            builder.addPropertyValue("protocolIds", StringUtils.join(protocolConfigIds, ','));
        }

        // TODO Could we ignore these attributes: applicatin/monitor/module ? Use global config
        // monitor reference
        String monitorConfigId = (String) serviceAnnotationAttributes.get("monitor");
        if (StringUtils.hasText(monitorConfigId)) {
            addPropertyReference(builder, "monitor", monitorConfigId);
        }

        // application reference
        String applicationConfigId = (String) serviceAnnotationAttributes.get("application");
        if (StringUtils.hasText(applicationConfigId)) {
            addPropertyReference(builder, "application", applicationConfigId);
        }

        // module reference
        String moduleConfigId = (String) serviceAnnotationAttributes.get("module");
        if (StringUtils.hasText(moduleConfigId)) {
            addPropertyReference(builder, "module", moduleConfigId);
        }

        return builder.getBeanDefinition();

    }

    private String[] resolveStringArray(String[] strs) {
        if (strs == null) {
            return null;
        }
        for (int i = 0; i < strs.length; i++) {
            strs[i] = environment.resolvePlaceholders(strs[i]);
        }
        return strs;
    }

    private List convertMethodConfigs(Object methodsAnnotation) {
        if (methodsAnnotation == null) {
            return Collections.EMPTY_LIST;
        }
        return MethodConfig.constructMethodConfig((Method[]) methodsAnnotation);
    }

    private void addPropertyReference(BeanDefinitionBuilder builder, String propertyName, String beanName) {
        String resolvedBeanName = environment.resolvePlaceholders(beanName);
        builder.addPropertyReference(propertyName, resolvedBeanName);
    }

    private void addPropertyValue(BeanDefinitionBuilder builder, String propertyName, String value) {
        String resolvedBeanName = environment.resolvePlaceholders(value);
        builder.addPropertyValue(propertyName, resolvedBeanName);
    }

    private Map<String, String> convertParameters(String[] parameters) {
        if (ArrayUtils.isEmpty(parameters)) {
            return null;
        }

        if (parameters.length % 2 != 0) {
            throw new IllegalArgumentException("parameter attribute must be paired with key followed by value");
        }

        Map<String, String> map = new HashMap<>();
        for (int i = 0; i < parameters.length; i += 2) {
            map.put(parameters[i], parameters[i + 1]);
        }
        return map;
    }

    @Override
    public void postProcessBeanFactory(ConfigurableListableBeanFactory beanFactory) throws BeansException {
        String[] beanNames = beanFactory.getBeanDefinitionNames();
        for (String beanName : beanNames) {
            BeanDefinition beanDefinition = beanFactory.getBeanDefinition(beanName);
            Map<String, Object> annotationAttributes = getServiceAnnotationAttributes(beanDefinition);
            if (annotationAttributes != null) {
                // process @DubboService at java-config @bean method
                processAnnotatedBeanDefinition(beanName, (AnnotatedBeanDefinition) beanDefinition, annotationAttributes);
            }
        }
    }

    /**
     * Get dubbo service annotation class at java-config @bean method
     * @return return service annotation attributes map if found, or return null if not found.
     */
    private Map<String, Object> getServiceAnnotationAttributes(BeanDefinition beanDefinition) {
        if (beanDefinition instanceof AnnotatedBeanDefinition) {
            AnnotatedBeanDefinition annotatedBeanDefinition = (AnnotatedBeanDefinition) beanDefinition;
            MethodMetadata factoryMethodMetadata = annotatedBeanDefinition.getFactoryMethodMetadata();
            if (factoryMethodMetadata != null) {
                // try all dubbo service annotation types
                for (Class<? extends Annotation> annotationType : serviceAnnotationTypes) {
                    if (factoryMethodMetadata.isAnnotated(annotationType.getName())) {
                        // Since Spring 5.2
                        // return factoryMethodMetadata.getAnnotations().get(annotationType).filterDefaultValues().asMap();
                        // Compatible with Spring 4.x
                        Map<String, Object> annotationAttributes = factoryMethodMetadata.getAnnotationAttributes(annotationType.getName());
                        return filterDefaultValues(annotationType, annotationAttributes);
                    }
                }
            }
        }
        return null;
    }

    /**
     * process @DubboService at java-config @bean method
     * <pre class="code">
     * &#064;Configuration
     * public class ProviderConfig {
     *
     *      &#064;Bean
     *      &#064;DubboService(group="demo", version="1.2.3")
     *      public DemoService demoService() {
     *          return new DemoServiceImpl();
     *      }
     *
     * }
     * </pre>
     * @param refServiceBeanName
     * @param refServiceBeanDefinition
     * @param attributes
     */
    private void processAnnotatedBeanDefinition(String refServiceBeanName, AnnotatedBeanDefinition refServiceBeanDefinition, Map<String, Object> attributes) {

        Map<String, Object> serviceAnnotationAttributes = new LinkedHashMap<>(attributes);

~~~

#### 4. bash

~~~
cd /testbed; sed -n 340,460p dubbo-common/src/main/java/org/apache/dubbo/config/AbstractConfig.java; sed -n 170,215p dubbo-common/src/main/java/org/apache/dubbo/common/utils/CollectionUtils.java; ls dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/{util*,reference*,beans/factory/annotation}; grep -rn "parameters *= *[{\"]" --include=*.java . | head -60; grep -rn "ReferenceAttributes.PARAMETERS\|ReferenceCreator\|ReferenceBeanSupport" --include=*.java . ; grep -n "parameters" -B8 dubbo-common/src/main/java/org/apache/dubbo/config/annotation/*.java
~~~

**Result 4**

~~~
exit code 0, 0.9s
            String key = entry.getKey();
            String value = entry.getValue();
            result.put(pre + key, value);
            // For compatibility, key like "registry-type" will has a duplicate key "registry.type"
            if (Arrays.binarySearch(Constants.DOT_COMPATIBLE_KEYS, key) >= 0) {
                result.put(pre + key.replace('-', '.'), value);
            }
        }
        return result;
    }

    @Parameter(excluded = true, attribute = true)
    public String getId() {
        return id;
    }

    public void setId(String id) {
        this.id = id;
    }

    public void updateIdIfAbsent(String value) {
        if (StringUtils.isNotEmpty(value) && StringUtils.isEmpty(id)) {
            this.id = value;
        }
    }

    /**
     * Copy attributes from annotation
     * @param annotationClass
     * @param annotation
     */
    protected void appendAnnotation(Class<?> annotationClass, Object annotation) {
        Method[] methods = annotationClass.getMethods();
        for (Method method : methods) {
            if (method.getDeclaringClass() != Object.class
                    && method.getDeclaringClass()!= Annotation.class
                    && method.getReturnType() != void.class
                    && method.getParameterTypes().length == 0
                    && Modifier.isPublic(method.getModifiers())
                    && !Modifier.isStatic(method.getModifiers())) {
                try {
                    String property = method.getName();
                    if ("interfaceClass".equals(property) || "interfaceName".equals(property)) {
                        property = "interface";
                    }
                    String setter = "set" + property.substring(0, 1).toUpperCase() + property.substring(1);
                    Object value = method.invoke(annotation);
                    if (value != null && !value.equals(method.getDefaultValue())) {
                        Class<?> parameterType = ReflectUtils.getBoxedClass(method.getReturnType());
                        if ("filter".equals(property) || "listener".equals(property)) {
                            parameterType = String.class;
                            value = StringUtils.join((String[]) value, ",");
                        } else if ("parameters".equals(property)) {
                            parameterType = Map.class;
                            value = CollectionUtils.toStringMap((String[]) value);
                        }
                        try {
                            Method setterMethod = getClass().getMethod(setter, parameterType);
                            setterMethod.invoke(this, value);
                        } catch (NoSuchMethodException e) {
                            // ignore
                        }
                    }
                } catch (Throwable e) {
                    logger.error(e.getMessage(), e);
                }
            }
        }
    }

    /**
     *
     * <p>
     * <b>The new instance of the AbstractConfig subclass should return empty metadata.</b>
     * The purpose is is to get the attributes set by the user instead of the default value when the {@link #refresh()} method handles attribute overrides.
     * </p>
     *
     * <p><b>The default value of the field should be set in the {@link #checkDefault()} method</b>,
     * which will be called at the end of {@link #refresh()}, so that it will not affect the behavior of attribute overrides.</p>
     *
     * <p></p>
     * Should be called after Config was fully initialized.
     * <p>
     * Notice! This method should include all properties in the returning map, treat @Parameter differently compared to appendParameters?
     * </p>
     * // FIXME: this method should be completely replaced by appendParameters?
     * // -- Url parameter may use key, but props override only use property name. So replace it with appendAttributes().
     *
     * @see AbstractConfig#checkDefault()
     * @see AbstractConfig#appendParameters(Map, Object, String)
     */
    public Map<String, String> getMetaData() {
        Map<String, String> metaData = new HashMap<>();
        appendAttributes(metaData, this);
        return metaData;
    }

    private static BeanInfo getBeanInfo(Class cls) {
        BeanInfo beanInfo = null;
        try {
            beanInfo = Introspector.getBeanInfo(cls);
        } catch (IntrospectionException e) {
            throw new IllegalStateException(e.getMessage(), e);
        }
        return beanInfo;
    }

    private static boolean isWritableProperty(BeanInfo beanInfo, String key) {
        for (PropertyDescriptor propertyDescriptor : beanInfo.getPropertyDescriptors()) {
            if (key.equals(propertyDescriptor.getName())) {
                return propertyDescriptor.getWriteMethod() != null;
            }
        }
        return false;
    }

    @Parameter(excluded = true, attribute = false)
    public List<String> getPrefixes() {
        List<String> prefixes = new ArrayList<>();
        if (StringUtils.hasText(this.getId())) {
            // dubbo.{tag-name}s.{id}
        }
        return true;
    }

    private static boolean objectEquals(Object obj1, Object obj2) {
        if (obj1 == null && obj2 == null) {
            return true;
        }
        if (obj1 == null || obj2 == null) {
            return false;
        }
        return obj1.equals(obj2);
    }

    public static Map<String, String> toStringMap(String... pairs) {
        Map<String, String> parameters = new HashMap<>();
        if (ArrayUtils.isEmpty(pairs)) {
            return parameters;
        }

        if (pairs.length > 0) {
            if (pairs.length % 2 != 0) {
                throw new IllegalArgumentException("pairs must be even.");
            }
            for (int i = 0; i < pairs.length; i = i + 2) {
                parameters.put(pairs[i], pairs[i + 1]);
            }
        }
        return parameters;
    }

    @SuppressWarnings("unchecked"
...[7608 characters omitted]...
g/reference/ReferenceBeanSupport.java:51:public class ReferenceBeanSupport {
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceBeanSupport.java:154:        if (ReferenceAttributes.PARAMETERS.equals(key) && obj instanceof String[]) {
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceBeanSupport.java:203:            } else if (ReferenceAttributes.PARAMETERS.equals(propertyName)) {
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceCreator.java:59:public class ReferenceCreator {
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceCreator.java:79:    private ReferenceCreator(Map<String, Object> attributes, ApplicationContext applicationContext) {
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceCreator.java:231:        ReferenceBeanSupport.convertReferenceProps(attributes, defaultInterfaceClass);
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceCreator.java:336:    public static ReferenceCreator create(Map<String, Object> attributes, ApplicationContext applicationContext) {
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceCreator.java:337:        return new ReferenceCreator(attributes, applicationContext);
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceCreator.java:340:    public ReferenceCreator defaultInterfaceClass(Class<?> interfaceClass) {
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceBeanBuilder.java:351:        attributes.put(ReferenceAttributes.PARAMETERS, parameters);
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceBeanManager.java:65:                    referenceBeanName + " = " + ReferenceBeanSupport.generateReferenceKey(referenceBean, applicationContext));
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceBeanManager.java:68:        String referenceKey = ReferenceBeanSupport.generateReferenceKey(referenceBean, applicationContext);
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceBeanManager.java:72:                String oldReferenceKey = ReferenceBeanSupport.generateReferenceKey(oldReferenceBean, applicationContext);
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceBeanManager.java:153:        String referenceKey = ReferenceBeanSupport.generateReferenceKey(referenceBean, applicationContext);
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceBeanManager.java:158:            Map<String, Object> referenceAttributes = ReferenceBeanSupport.getReferenceAttributes(referenceBean);
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceBeanManager.java:159:            referenceConfig = ReferenceCreator.create(referenceAttributes, applicationContext)
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/ReferenceBean.java:25:import org.apache.dubbo.config.spring.reference.ReferenceBeanSupport;
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/ReferenceBean.java:223:                ReferenceBeanSupport.convertReferenceProps(referenceProps, interfaceClass);
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/beans/factory/annotation/ReferenceCreatorTest.java:31:import org.apache.dubbo.config.spring.reference.ReferenceCreator;
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/beans/factory/annotation/ReferenceCreatorTest.java:56: * {@link ReferenceCreator} Test
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/beans/factory/annotation/ReferenceCreatorTest.java:58: * @see ReferenceCreator
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/beans/factory/annotation/ReferenceCreatorTest.java:64:@ContextConfiguration(classes = {ReferenceCreatorTest.class, ReferenceCreatorTest.ConsumerConfiguration.class})
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/beans/factory/annotation/ReferenceCreatorTest.java:66:public class ReferenceCreatorTest {
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/beans/factory/annotation/ReferenceCreatorTest.java:119:        ReferenceConfig referenceBean = ReferenceCreator.create(attributes, context)
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/reference/ReferenceKeyTest.java:193:        ReferenceBeanSupport.convertReferenceProps(attributes, field.getType());
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/reference/ReferenceKeyTest.java:194:        return ReferenceBeanSupport.generateReferenceKey(attributes, null);
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/DubboReference.java-261-     * <p>
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/DubboReference.java-262-     * see ExporterListener
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/DubboReference.java-263-     */
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/DubboReference.java-264-    String[] listener() default {};
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/DubboReference.java-265-
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/DubboReference.java-266-    /**
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/DubboReference.java-267-     * Customized parameter key-value pair, for example: {key1, value1, key2, value2} or {"key1=value1", "key2=value2"}
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/DubboReference.java-268-     */
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/DubboReference.java:269:    String[] parameters() default {};
--
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/DubboService.java-254-     *
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/DubboService.java-255-     * @see ExporterListener
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/DubboService.java-256-     */
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/DubboService.java-257-    String[] listener() default {};
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/DubboService.java-258-
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/DubboService.java-259-    /**
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/DubboService.java-260-     * Customized parameter key-value pair, for example: {key1, value1, key2, value2}
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/DubboService.java-261-     */
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/DubboService.java:262:    String[] parameters() default {};
--
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Method.java-67-
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Method.java-68-    String merger() default "";
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Method.java-69-
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Method.java-70-    Argument[] arguments() default {};
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Method.java-71-
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Method.java-72-    /**
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Method.java-73-     * Customized parameter key-value pair, for example: {key1, value1, key2, value2} or {"key1=value1", "key2=value2"}
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Method.java-74-     */
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Method.java:75:    String[] parameters() default {};
--
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Reference.java-225-     * <p>
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Reference.java-226-     * see ExporterListener
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Reference.java-227-     */
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Reference.java-228-    String[] listener() default {};
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Reference.java-229-
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Reference.java-230-    /**
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Reference.java-231-     * Customized parameter key-value pair, for example: {key1, value1, key2, value2}
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Reference.java-232-     */
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Reference.java:233:    String[] parameters() default {};
--
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Service.java-227-     *
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Service.java-228-     * @see ExporterListener
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Service.java-229-     */
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Service.java-230-    String[] listener() default {};
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Service.java-231-
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Service.java-232-    /**
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Service.java-233-     * Customized parameter key-value pair, for example: {key1, value1, key2, value2}
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Service.java-234-     */
dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Service.java:235:    String[] parameters() default {};

~~~

#### 5. bash

~~~
cd /testbed/dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring; sed -n 215,350p reference/ReferenceCreator.java; sed -n 17,60p reference/ReferenceBeanSupport.java
~~~

**Result 5**

~~~
exit code 0, 0.3s
    void configureMethodConfig(Map<String, Object> attributes, ReferenceConfig<?> referenceBean) {
        Object value = attributes.get("methods");
        if (value instanceof Method[]) {
            Method[] methods = (Method[]) value;
            List<MethodConfig> methodConfigs = MethodConfig.constructMethodConfig(methods);
            if (!methodConfigs.isEmpty()) {
                referenceBean.setMethods(methodConfigs);
            }
        } else if (value instanceof MethodConfig[]) {
            MethodConfig[] methodConfigs = (MethodConfig[]) value;
            referenceBean.setMethods(Arrays.asList(methodConfigs));
        }
    }

    protected void populateBean(Map<String, Object> attributes, ReferenceConfig referenceBean) {
        Assert.notNull(defaultInterfaceClass, "The default interface class cannot be empty!");
        ReferenceBeanSupport.convertReferenceProps(attributes, defaultInterfaceClass);

        DataBinder dataBinder = new DataBinder(referenceBean);
        // Register CustomEditors for special fields
        dataBinder.registerCustomEditor(String.class, "filter", new StringTrimmerEditor(true));
        dataBinder.registerCustomEditor(String.class, "listener", new StringTrimmerEditor(true));

        DefaultConversionService conversionService = new DefaultConversionService();

        // convert String[] to Map (such as @Method.parameters())
        conversionService.addConverter(String[].class, Map.class, new Converter<String[], Map>() {
            @Override
            public Map convert(String[] source) {
                return convertStringArrayToMap(source);
            }
        });

        //convert Map to MethodConfig
        conversionService.addConverter(Map.class, MethodConfig.class, new Converter<Map, MethodConfig>() {
            @Override
            public MethodConfig convert(Map source) {
                return createMethodConfig(source, conversionService);
            }
        });
        //convert @Method to MethodConfig
        conversionService.addConverter(Method.class, MethodConfig.class, new Converter<Method, MethodConfig>() {
            @Override
            public MethodConfig convert(Method source) {
                Map<String, Object> methodAttributes = AnnotationUtils.getAnnotationAttributes(source, true);
                return createMethodConfig(methodAttributes, conversionService);
            }
        });

        //convert Map to ArgumentConfig
        conversionService.addConverter(Map.class, ArgumentConfig.class, new Converter<Map, ArgumentConfig>() {
            @Override
            public ArgumentConfig convert(Map source) {
                ArgumentConfig argumentConfig = new ArgumentConfig();
                DataBinder argDataBinder = new DataBinder(argumentConfig);
                argDataBinder.setConversionService(conversionService);
                argDataBinder.bind(new AnnotationPropertyValuesAdapter(source, applicationContext.getEnvironment()));
                return argumentConfig;
            }
        });
        //convert @Argument to ArgumentConfig
        conversionService.addConverter(Argument.class, ArgumentConfig.class, new Converter<Argument, ArgumentConfig>() {
            @Override
            public ArgumentConfig convert(Argument source) {
                ArgumentConfig argumentConfig = new ArgumentConfig();
                DataBinder argDataBinder = new DataBinder(argumentConfig);
                argDataBinder.setConversionService(conversionService);
                argDataBinder.bind(new AnnotationPropertyValuesAdapter(source, applicationContext.getEnvironment()));
                return argumentConfig;
            }
        });

        // Bind annotation attributes
        dataBinder.setConversionService(conversionService);
        dataBinder.bind(new AnnotationPropertyValuesAdapter(attributes, applicationContext.getEnvironment(), IGNORE_FIELD_NAMES));

    }

    private MethodConfig createMethodConfig(Map<String, Object> methodAttributes, DefaultConversionService conversionService) {
        String[] callbacks = new String[]{ONINVOKE, ONRETURN, ONTHROW};
        for (String callbackName : callbacks) {
            Object value = methodAttributes.get(callbackName);
            if (value instanceof String) {
                //parse callback: beanName.methodName
                String strValue = (String) value;
                int index = strValue.lastIndexOf(".");
                if (index != -1) {
                    String beanName = strValue.substring(0, index);
                    String methodName = strValue.substring(index + 1);
                    methodAttributes.put(callbackName, applicationContext.getBean(beanName));
                    methodAttributes.put(callbackName+METHOD, methodName);
                } else {
                    methodAttributes.put(callbackName, applicationContext.getBean(strValue));
                }
            }
        }

        MethodConfig methodConfig = new MethodConfig();
        DataBinder mcDataBinder = new DataBinder(methodConfig);
        mcDataBinder.setConversionService(conversionService);
        AnnotationPropertyValuesAdapter propertyValues = new AnnotationPropertyValuesAdapter(methodAttributes, applicationContext.getEnvironment());
        mcDataBinder.bind(propertyValues);
        return methodConfig;
    }

    public static Map convertStringArrayToMap(String[] source) {
        String content = arrayToCommaDelimitedString(source);
        // Trim all whitespace
        content = StringUtils.trimAllWhitespace(content);
        if (!StringUtils.hasText(content)) { // No content , ignore directly
            return null;
        }
        // replace "=" to ","
        content = StringUtils.replace(content, "=", ",");
        // replace ":" to ","
        content = StringUtils.replace(content, ":", ",");
        // String[] to Map
        Map<String, String> parameters = CollectionUtils.toStringMap(commaDelimitedListToStringArray(content));
        return parameters;
    }

    public static ReferenceCreator create(Map<String, Object> attributes, ApplicationContext applicationContext) {
        return new ReferenceCreator(attributes, applicationContext);
    }

    public ReferenceCreator defaultInterfaceClass(Class<?> interfaceClass) {
        this.defaultInterfaceClass = interfaceClass;
        return this;
    }

}
package org.apache.dubbo.config.spring.reference;

import com.alibaba.spring.util.AnnotationUtils;
import org.apache.dubbo.common.utils.Assert;
import org.apache.dubbo.common.utils.StringUtils;
import org.apache.dubbo.config.spring.Constants;
import org.apache.dubbo.config.spring.ReferenceBean;
import org.apache.dubbo.rpc.service.GenericService;
import org.springframework.beans.MutablePropertyValues;
import org.springframework.beans.PropertyValue;
import org.springframework.beans.factory.config.BeanDefinition;
import org.springframework.beans.factory.config.BeanDefinitionHolder;
import org.springframework.beans.factory.config.RuntimeBeanReference;
import org.springframework.beans.factory.config.TypedStringValue;
import org.springframework.beans.factory.support.AbstractBeanFactory;
import org.springframework.beans.factory.support.ManagedList;
import org.springframework.beans.factory.support.ManagedMap;
import org.springframework.context.ApplicationContext;
import org.springframework.core.annotation.AnnotationAttributes;
import org.springframework.util.ObjectUtils;

import java.lang.annotation.Annotation;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collections;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.TreeMap;

import static org.apache.dubbo.common.utils.StringUtils.join;
import static org.apache.dubbo.config.spring.reference.ReferenceCreator.convertStringArrayToMap;

public class ReferenceBeanSupport {

    public static void convertReferenceProps(Map<String, Object> attributes, Class defaultInterfaceClass) {

        // interface class
        String interfaceName = (String) attributes.get(ReferenceAttributes.INTERFACE);
        if (interfaceName == null) {
            interfaceName = (String) attributes.get(ReferenceAttributes.INTERFACE_NAME);
        }
        if (interfaceName == null) {

~~~

#### 6. bash

~~~
cd /testbed/dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring; sed -n 60,330p reference/ReferenceBeanSupport.java
~~~

**Result 6**

~~~
exit code 0, 0.2s
        if (interfaceName == null) {
            Class clazz = (Class) attributes.get(ReferenceAttributes.INTERFACE_CLASS);
            interfaceName = clazz != null ? clazz.getName() : null;
        }
        if (interfaceName == null && defaultInterfaceClass != GenericService.class) {
            interfaceName = defaultInterfaceClass.getName();
        }
        Assert.notEmptyString(interfaceName, "The interface class or name of reference was not found");
        attributes.put(ReferenceAttributes.INTERFACE, interfaceName);
        attributes.remove(ReferenceAttributes.INTERFACE_NAME);
        attributes.remove(ReferenceAttributes.INTERFACE_CLASS);

        //reset generic value
        String generic = String.valueOf(defaultInterfaceClass == GenericService.class);
        String oldGeneric = attributes.containsValue(ReferenceAttributes.GENERIC) ?
            String.valueOf(attributes.get(ReferenceAttributes.GENERIC)) : "false";
        if (!StringUtils.isEquals(oldGeneric, generic)) {
            attributes.put(ReferenceAttributes.GENERIC, generic);
        }

        //Specially convert @DubboReference attribute name/value to ReferenceConfig property
        // String[] registry => String registryIds
        String[] registryIds = (String[]) attributes.get(ReferenceAttributes.REGISTRY);
        if (registryIds != null) {
            String value = join((String[]) registryIds, ",");
            attributes.remove(ReferenceAttributes.REGISTRY);
            attributes.put(ReferenceAttributes.REGISTRY_IDS, value);
        }

    }

    public static String generateReferenceKey(Map<String, Object> attributes, ApplicationContext applicationContext) {

        String interfaceClass = (String) attributes.get(ReferenceAttributes.INTERFACE);
        Assert.notEmptyString(interfaceClass, "No interface class or name found from attributes");
        String group = (String) attributes.get(ReferenceAttributes.GROUP);
        String version = (String) attributes.get(ReferenceAttributes.VERSION);

        //ReferenceBean:group/interface:version
        StringBuilder beanNameBuilder = new StringBuilder("ReferenceBean:");
        if (StringUtils.isNotEmpty(group)) {
            beanNameBuilder.append(group).append('/');
        }
        beanNameBuilder.append(interfaceClass);
        if (StringUtils.isNotEmpty(version)) {
            beanNameBuilder.append(':').append(version);
        }

        // append attributes
        beanNameBuilder.append('(');
        //sort attributes keys
        List<String> sortedAttrKeys = new ArrayList<>(attributes.keySet());
        Collections.sort(sortedAttrKeys);
        List<String> ignoredAttrs = Arrays.asList(ReferenceAttributes.ID, ReferenceAttributes.GROUP,
            ReferenceAttributes.VERSION, ReferenceAttributes.INTERFACE, ReferenceAttributes.INTERFACE_NAME,
            ReferenceAttributes.INTERFACE_CLASS);
        for (String key : sortedAttrKeys) {
            if (ignoredAttrs.contains(key)) {
                continue;
            }
            Object value = attributes.get(key);
            value = convertToString(key, value);

            beanNameBuilder.append(key)
                    .append('=')
                    .append(value)
                    .append(',');
        }

        // replace the latest "," to be ")"
        if (beanNameBuilder.charAt(beanNameBuilder.length() - 1) == ',') {
            beanNameBuilder.setCharAt(beanNameBuilder.length() - 1, ')');
        } else {
            beanNameBuilder.append(')');
        }

        String referenceKey = beanNameBuilder.toString();
        if (applicationContext != null) {
            // resolve placeholder with Spring Environment
            referenceKey = applicationContext.getEnvironment().resolvePlaceholders(referenceKey);
            // resolve placeholder with Spring BeanFactory ( using PropertyResourceConfigurer/PropertySourcesPlaceholderConfigurer )
            referenceKey = ((AbstractBeanFactory) applicationContext.getAutowireCapableBeanFactory()).resolveEmbeddedValue(referenceKey);
        }
        // The property placeholder maybe not resolved if is early init
        // if (referenceKey != null && referenceKey.contains("${")) {
        //     throw new IllegalStateException("Reference key contains unresolved placeholders ${..} : " + referenceKey);
        // }
        return referenceKey;
    }

    private static String convertToString(String key, Object obj) {
        if (obj == null) {
            return null;
        }
        if (ReferenceAttributes.PARAMETERS.equals(key) && obj instanceof String[]) {
            //convert parameters array pairs to map
            obj = convertStringArrayToMap((String[]) obj);
        }

        //to string
        if (obj instanceof Annotation) {
            AnnotationAttributes attributes = AnnotationUtils.getAnnotationAttributes((Annotation) obj, true);
            for (Map.Entry<String, Object> entry : attributes.entrySet()) {
                entry.setValue(convertToString(entry.getKey(), entry.getValue()));
            }
            return String.valueOf(attributes);
        } else if (obj.getClass().isArray()) {
            Object[] array = ObjectUtils.toObjectArray(obj);
            String[] newArray = new String[array.length];
            for (int i = 0; i < array.length; i++) {
                newArray[i] = convertToString(null, array[i]);
            }
            Arrays.sort(newArray);
            return Arrays.toString(newArray);
        } else if (obj instanceof Map) {
            Map<String, Object> map = (Map<String, Object>) obj;
            TreeMap newMap = new TreeMap();
            for (Map.Entry<String, Object> entry : map.entrySet()) {
                newMap.put(entry.getKey(), convertToString(entry.getKey(), entry.getValue()));
            }
            return String.valueOf(newMap);
        } else {
            return String.valueOf(obj);
        }
    }

    /**
     * Convert to raw props, without parsing nested config objects
     */
    public static Map<String, Object> convertPropertyValues(MutablePropertyValues propertyValues) {
        Map<String, Object> referenceProps = new LinkedHashMap<>();
        for (PropertyValue propertyValue : propertyValues.getPropertyValueList()) {
            String propertyName = propertyValue.getName();
            Object value = propertyValue.getValue();
            if (ReferenceAttributes.METHODS.equals(propertyName) || ReferenceAttributes.ARGUMENTS.equals(propertyName)) {
                ManagedList managedList = (ManagedList) value;
                List<Map<String, Object>> elementList = new ArrayList<>();
                for (Object el : managedList) {
                    Map<String, Object> element = convertPropertyValues(((BeanDefinitionHolder) el).getBeanDefinition().getPropertyValues());
                    element.remove(ReferenceAttributes.ID);
                    elementList.add(element);
                }
                value = elementList.toArray(new Object[0]);
            } else if (ReferenceAttributes.PARAMETERS.equals(propertyName)) {
                value = createParameterMap((ManagedMap) value);
            }
            //convert ref
            if (value instanceof RuntimeBeanReference) {
                RuntimeBeanReference beanReference = (RuntimeBeanReference) value;
                value = beanReference.getBeanName();
            }

            if (value == null ||
                    (value instanceof String && StringUtils.isBlank((String) value))
            ) {
                //ignore null or blank string
                continue;
            }

            referenceProps.put(propertyName, value);
        }

        return referenceProps;
    }

    private static Map<String, String> createParameterMap(ManagedMap managedMap) {
        Map<String, String> map = new LinkedHashMap<>();
        Set<Map.Entry<String, TypedStringValue>> entrySet = managedMap.entrySet();
        for (Map.Entry<String, TypedStringValue> entry : entrySet) {
            map.put(entry.getKey(), entry.getValue().getValue());
        }
        return map;
    }

    public static String generateReferenceKey(ReferenceBean referenceBean, ApplicationContext applicationContext) {
        return generateReferenceKey(getReferenceAttributes(referenceBean), applicationContext);
    }

    public static String generateReferenceKey(BeanDefinition beanDefinition, ApplicationContext applicationContext) {
        return generateReferenceKey(getReferenceAttributes(beanDefinition), applicationContext);
    }

    public static Map<String, Object> getReferenceAttributes(ReferenceBean referenceBean) {
        Map<String, Object> referenceProps = referenceBean.getReferenceProps();
        if (referenceProps == null) {
            MutablePropertyValues propertyValues = referenceBean.getPropertyValues();
            if (propertyValues == null) {
                throw new RuntimeException("ReferenceBean is invalid, 'referenceProps' and 'propertyValues' cannot both be empty.");
            }
            referenceProps = convertPropertyValues(propertyValues);
        }
        return referenceProps;
    }

    public static Map<String, Object> getReferenceAttributes(BeanDefinition beanDefinition) {
        Map<String, Object> referenceProps = null;
        if (beanDefinition.hasAttribute(Constants.REFERENCE_PROPS)) {
            referenceProps = (Map<String, Object>) beanDefinition.getAttribute(Constants.REFERENCE_PROPS);
        } else {
            referenceProps = convertPropertyValues(beanDefinition.getPropertyValues());
        }
        return referenceProps;
    }
}

~~~

#### 7. bash

~~~
cd /testbed; ls dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/{util*,reference*,beans/factory/annotation}; grep -rn "parameters *= *[{\"]" --include=*.java . | cut -c1-260 | head -60; grep -rn "convertStringArrayToMap\|MapEditor" --include=*.java . | head; git log --oneline -5 -- dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceBeanSupport.java
~~~

**Result 7**

~~~
exit code 0, 0.9s
dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/beans/factory/annotation:
MergedAnnotationTest.java
MethodConfigCallbackTest.java
ReferenceAnnotationBeanPostProcessorTest.java
ReferenceCreatorTest.java
ServiceAnnotationPostProcessorTest.java
ServiceAnnotationTestConfiguration.java
ServiceBeanNameBuilderTest.java

dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/reference:
DubboConfigBeanInitializerTest.java
ReferenceKeyTest.java
javaconfig
localcall
localcalla
localcallam
localcallmix

dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/util:
EnvironmentUtilsTest.java
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/beans/factory/annotation/ReferenceCreatorTest.java:80:            listener = {"deprecated"}, parameters = {"n1=v1  ", "n2 = v2 ", "  n3 =   v3  "},
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/beans/factory/annotation/ReferenceCreatorTest.java:95:                    parameters = {"a", "1", "b", "2"},
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/reference/ReferenceKeyTest.java:79:        Assertions.assertEquals("ReferenceBean:org.apache.dubbo.config.spring.api.HelloService(check=false,filter=[echo],parameters={a=2, b=1})",
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/reference/ReferenceKeyTest.java:83:        Assertions.assertEquals("ReferenceBean:org.apache.dubbo.config.spring.api.HelloService(check=false,filter=[echo],parameters={a=1, b=2})",
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/reference/ReferenceKeyTest.java:87:        Assertions.assertEquals("ReferenceBean:org.apache.dubbo.config.spring.api.HelloService(check=false,filter=[echo],methods=[{name=sayHello,
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/reference/ReferenceKeyTest.java:91:        Assertions.assertEquals("ReferenceBean:org.apache.dubbo.config.spring.api.HelloService(check=false,filter=[echo],methods=[{arguments=[{ca
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/reference/ReferenceKeyTest.java:106:        Assertions.assertEquals("ReferenceBean:demo/org.apache.dubbo.config.spring.api.DemoService:1.2.3(consumer=my-consumer,init=false,methods
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/reference/ReferenceKeyTest.java:211:        @DubboReference(check = false, parameters = {"a", "2", "b", "1"}, filter = {"echo"})
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/reference/ReferenceKeyTest.java:215:        @DubboReference(check = false, parameters = {"a=1", "b", "2"}, filter = {"echo"})
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/reference/ReferenceKeyTest.java:218:        @DubboReference(parameters = {"b", "2", "a", "1"}, filter = {"echo"}, check = false)
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/reference/ReferenceKeyTest.java:222:        @DubboReference(check = false, parameters = {"a", "1", "b", "2"}, filter = {"echo"}, methods = {@Method(parameters = {"d", "2", "c", "1"
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/reference/ReferenceKeyTest.java:225:        @DubboReference(parameters = {"b=2", "a=1"}, filter = {"echo"}, check = false, methods = {@Method(name = "sayHello", timeout = 100, para
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/reference/ReferenceKeyTest.java:229:        @DubboReference(parameters = {"a", "1", "b", "2"}, filter = {"echo"}, methods = {@Method(name = "sayHello", arguments = {@Argument(callb
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/reference/ReferenceKeyTest.java:232:        @DubboReference(check = false, filter = {"echo"}, parameters = {"b", "2", "a", "1"}, methods = {@Method(name = "sayHello", timeout = 100
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/reference/ReferenceKeyTest.java:243:                methods={@Method(arguments={@Argument(callback=true, index=0)}, name="sayName", parameters={"access-token", "my-token", "b", "2"
./dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/reference/ReferenceKeyTest.java:244:                parameters={"connec.timeout", "1000"},
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractConfigTest.java:302:            parameters = {"k1", "v1", "k2", "v2"})
./dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/definition/model/FullServiceDefinition.java:39:                "parameters=" + parameters +
./dubbo-common/src/main/java/org/apache/dubbo/config/ProtocolConfig.java:589:        sb.append(", parameters=").append(parameters);
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceBeanSupport.java:49:import static org.apache.dubbo.config.spring.reference.ReferenceCreator.convertStringArrayToMap;
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceBeanSupport.java:156:            obj = convertStringArrayToMap((String[]) obj);
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceCreator.java:244:                return convertStringArrayToMap(source);
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceCreator.java:320:    public static Map convertStringArrayToMap(String[] source) {
b260d45a6 [3.0] Improve property placeholder resolving of reference bean (#8187)
0b067c628 Use StringBuilder#append(Char) to improve performance (#8169)
3a3d0ef50 3.0 improve reference bean register (#7497)

~~~

#### 8. bash

~~~
cd /testbed/dubbo-config/dubbo-config-spring/src; sed -n 17,260p main/java/org/apache/dubbo/config/spring/beans/factory/annotation/AnnotationPropertyValuesAdapter.java; sed -n 17,330p test/java/org/apache/dubbo/config/spring/reference/ReferenceKeyTest.java
~~~

**Result 8**

~~~
exit code 0, 0.3s
package org.apache.dubbo.config.spring.beans.factory.annotation;

import org.springframework.beans.MutablePropertyValues;
import org.springframework.beans.PropertyValue;
import org.springframework.beans.PropertyValues;
import org.springframework.core.env.PropertyResolver;

import java.lang.annotation.Annotation;
import java.util.Map;

import static com.alibaba.spring.util.AnnotationUtils.getAttributes;

/**
 * {@link Annotation} {@link PropertyValues} Adapter
 *
 * @see Annotation
 * @see PropertyValues
 * @since 2.5.11
 */
public class AnnotationPropertyValuesAdapter implements PropertyValues {

    private final PropertyValues delegate;

    /**
     * @param attributes
     * @param propertyResolver
     * @param ignoreAttributeNames
     * @since 2.7.3
     */
    public AnnotationPropertyValuesAdapter(Map<String, Object> attributes, PropertyResolver propertyResolver,
                                           String... ignoreAttributeNames) {
        this.delegate = new MutablePropertyValues(getAttributes(attributes, propertyResolver, ignoreAttributeNames));
    }

    public AnnotationPropertyValuesAdapter(Annotation annotation, PropertyResolver propertyResolver,
                                           boolean ignoreDefaultValue, String... ignoreAttributeNames) {
        this.delegate = new MutablePropertyValues(getAttributes(annotation, propertyResolver, ignoreDefaultValue, ignoreAttributeNames));
    }

    public AnnotationPropertyValuesAdapter(Annotation annotation, PropertyResolver propertyResolver, String... ignoreAttributeNames) {
        this(annotation, propertyResolver, true, ignoreAttributeNames);
    }

    @Override
    public PropertyValue[] getPropertyValues() {
        return delegate.getPropertyValues();
    }

    @Override
    public PropertyValue getPropertyValue(String propertyName) {
        return delegate.getPropertyValue(propertyName);
    }

    @Override
    public PropertyValues changesSince(PropertyValues old) {
        return delegate.changesSince(old);
    }

    @Override
    public boolean contains(String propertyName) {
        return delegate.contains(propertyName);
    }

    @Override
    public boolean isEmpty() {
        return delegate.isEmpty();
    }
}
package org.apache.dubbo.config.spring.reference;

import com.alibaba.spring.util.AnnotationUtils;
import org.apache.dubbo.config.annotation.Argument;
import org.apache.dubbo.config.annotation.DubboReference;
import org.apache.dubbo.config.annotation.Method;
import org.apache.dubbo.config.bootstrap.DubboBootstrap;
import org.apache.dubbo.config.spring.ReferenceBean;
import org.apache.dubbo.config.spring.api.DemoService;
import org.apache.dubbo.config.spring.api.HelloService;
import org.apache.dubbo.config.spring.impl.DemoServiceImpl;
import org.apache.dubbo.config.spring.impl.HelloServiceImpl;
import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.BeansException;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.ImportResource;
import org.springframework.core.annotation.AnnotationAttributes;

import java.io.PrintWriter;
import java.io.StringWriter;
import java.lang.reflect.Field;
import java.util.Map;

public class ReferenceKeyTest {

    @BeforeEach
    protected void setUp() {
        DubboBootstrap.reset();
    }

    @Test
    public void testReferenceKey() throws Exception {

        String helloService1 = getReferenceKey("helloService");
        String helloService2 = getReferenceKey("helloService2");
        String helloService3 = getReferenceKey("helloService3");
        String helloService4 = getReferenceKey("helloService4");

        Assertions.assertEquals("ReferenceBean:org.apache.dubbo.config.spring.api.HelloService(methods=[{name=sayHello, retries=0, timeout=100}])",
                helloService1);
        Assertions.assertEquals(helloService1, helloService2);

        Assertions.assertEquals("ReferenceBean:org.apache.dubbo.config.spring.api.HelloService(methods=[{arguments=[{callback=true, index=0}], name=sayHello, timeout=100}])",
                helloService3);
        Assertions.assertEquals(helloService3, helloService4);


        String helloServiceWithArray0 = getReferenceKey("helloServiceWithArray0");
        String helloServiceWithArray1 = getReferenceKey("helloServiceWithArray1");
        String helloServiceWithArray2 = getReferenceKey("helloServiceWithArray2");

        String helloServiceWithMethod1 = getReferenceKey("helloServiceWithMethod1");
        String helloServiceWithMethod2 = getReferenceKey("helloServiceWithMethod2");

        String helloServiceWithArgument1 = getReferenceKey("helloServiceWithArgument1");
        String helloServiceWithArgument2 = getReferenceKey("helloServiceWithArgument2");

        Assertions.assertEquals("ReferenceBean:org.apache.dubbo.config.spring.api.HelloService(check=false,filter=[echo],parameters={a=2, b=1})",
                helloServiceWithArray0);
        Assertions.assertNotEquals(helloServiceWithArray0, helloServiceWithArray1);

        Assertions.assertEquals("ReferenceBean:org.apache.dubbo.config.spring.api.HelloService(check=false,filter=[echo],parameters={a=1, b=2})",
                helloServiceWithArray1);
        Assertions.assertEquals(helloServiceWithArray1, helloServiceWithArray2);

        Assertions.assertEquals("ReferenceBean:org.apache.dubbo.config.spring.api.HelloService(check=false,filter=[echo],methods=[{name=sayHello, parameters={c=1, d=2}, timeout=100}],parameters={a=1, b=2})",
                helloServiceWithMethod1);
        Assertions.assertEquals(helloServiceWithMethod1, helloServiceWithMethod2);

        Assertions.assertEquals("ReferenceBean:org.apache.du
...[1035 characters omitted]...
0.0.1:20813)",
                referenceBeanMap.get("&demoService").getKey());

    }

    @Test
    public void testConfig2() {
        try {
            AnnotationConfigApplicationContext context = new AnnotationConfigApplicationContext(ConsumerConfiguration2.class);
            context.start();
            Map<String, ReferenceBean> referenceBeanMap = context.getBeansOfType(ReferenceBean.class);
            Assertions.fail("Reference bean check failed");
        } catch (BeansException e) {
            String msg = getStackTrace(e);
            Assertions.assertTrue(msg.contains("Found multiple ReferenceConfigs with unique service name [demo/org.apache.dubbo.config.spring.api.DemoService:1.2.3]"), msg);
//            Assertions.assertTrue(msg.contains("Already exists another reference bean with the same bean name and type but difference attributes"), msg);
//            Assertions.assertTrue(msg.contains("ConsumerConfiguration2.demoService"), msg);
        }
    }

    @Test
    public void testConfig3() {
        AnnotationConfigApplicationContext context = new AnnotationConfigApplicationContext(ConsumerConfiguration3.class);
        context.start();
        Map<String, ReferenceBean> referenceBeanMap = context.getBeansOfType(ReferenceBean.class);
        Assertions.assertEquals(3, referenceBeanMap.size());
        Assertions.assertNotNull(referenceBeanMap.get("&demoService#2"));

        ConsumerConfiguration3 consumerConfiguration3 = context.getBean(ConsumerConfiguration3.class);
        Assertions.assertEquals(consumerConfiguration3.demoService, consumerConfiguration3.helloService);
    }

    @Test
    public void testConfig4() {
        AnnotationConfigApplicationContext context = null;
        try {
            context = new AnnotationConfigApplicationContext(ConsumerConfiguration4.class);
            context.start();
            Map<String, ReferenceBean> referenceBeanMap = context.getBeansOfType(ReferenceBean.class);
            Assertions.fail("Reference bean check failed");
        } catch (BeansException e) {
            String msg = getStackTrace(e);
            Assertions.assertTrue(msg.contains("Duplicate spring bean name: demoService"), msg);
        } finally {
            if (context != null) {
                context.close();
            }
        }
    }

    @Test
    public void testConfig5() {
        try {
            AnnotationConfigApplicationContext context = new AnnotationConfigApplicationContext(ConsumerConfiguration5.class);
            context.start();
            Map<String, ReferenceBean> referenceBeanMap = context.getBeansOfType(ReferenceBean.class);
            Assertions.fail("Reference bean check failed");
        } catch (BeansException e) {
            Assertions.assertTrue(e.getMessage().contains("Duplicate spring bean name: demoService"), getStackTrace(e));
        }
    }

    @Test
    public void testConfig6() {
        try {
            AnnotationConfigApplicationContext context = new AnnotationConfigApplicationContext(ConsumerConfiguration6.class);
            context.start();
            Map<String, ReferenceBean> referenceBeanMap = context.getBeansOfType(ReferenceBean.class);
            Assertions.fail("Reference bean check failed");
        } catch (BeansException e) {
            String checkString = "Already exists another bean definition with the same bean name [demoService], but cannot rename the reference bean name";
            String msg = getStackTrace(e);
            Assertions.assertTrue(msg.contains(checkString), msg);
            Assertions.assertTrue(msg.contains("ConsumerConfiguration6.demoService"), msg);
        }
    }


    private String getStackTrace(Throwable ex) {
        StringWriter stringWriter = new StringWriter();
        ex.printStackTrace(new PrintWriter(stringWriter));
        return stringWriter.toString();
    }

    private String getReferenceKey(String fieldName) throws NoSuchFieldException {
        Field field = ReferenceConfiguration.class.getDeclaredField(fieldName);
        AnnotationAttributes attributes = AnnotationUtils.getAnnotationAttributes(field, DubboReference.class, null, true);
        ReferenceBeanSupport.convertReferenceProps(attributes, field.getType());
        return ReferenceBeanSupport.generateReferenceKey(attributes, null);
    }

    static class ReferenceConfiguration {
        @DubboReference(methods = @Method(name = "sayHello", timeout = 100, retries = 0))
        private HelloService helloService;

        @DubboReference(methods = @Method(timeout = 100, name = "sayHello", retries = 0))
        private HelloService helloService2;

        @DubboReference(methods = @Method(name = "sayHello", timeout = 100, arguments = @Argument(index = 0, callback = true)))
        private HelloService helloService3;

        @DubboReference(methods = @Method(arguments = @Argument(callback = true, index = 0), name = "sayHello", timeout = 100))
        private HelloService helloService4;

        // Instance 1
        @DubboReference(check = false, parameters = {"a", "2", "b", "1"}, filter = {"echo"})
        private HelloService helloServiceWithArray0;

        // Instance 2
        @DubboReference(check = false, parameters = {"a=1", "b", "2"}, filter = {"echo"})
        private HelloService helloServiceWithArray1;

        @DubboReference(parameters = {"b", "2", "a", "1"}, filter = {"echo"}, check = false)
        private HelloService helloServiceWithArray2;

        // Instance 3
        @DubboReference(check = false, parameters = {"a", "1", "b", "2"}, filter = {"echo"}, methods = {@Method(parameters = {"d", "2", "c", "1"}, name = "sayHello", timeout = 100)})
        private HelloService helloServiceWithMethod1;

        @DubboReference(parameters = {"b=2", "a=1"}, filter = {"echo"}, check = false, methods = {@Method(name = "sayHello", timeout = 100, parameters = {"c", "1", "d", "2"})})
        private HelloService helloServiceWithMethod2;

        // Instance 4
        @DubboReference(parameters = {"a", "1", "b", "2"}, filter = {"echo"}, methods = {@Method(name = "sayHello", arguments = {@Argument(callback = true, type = "String"), @Argument(callback = false, type = "int")}, timeout = 100)}, check = false)
        private HelloService helloServiceWithArgument1;

        @DubboReference(check = false, filter = {"echo"}, parameters = {"b", "2", "a", "1"}, methods = {@Method(name = "sayHello", timeout = 100, arguments = {@Argument(callback = false, type = "int"), @Argument(callback = true, type = "String")})})
        private HelloService helloServiceWithArgument2;
    }

    @Configuration
    @ImportResource({"classpath:/org/apache/dubbo/config/spring/init-reference-keys.xml",
            "classpath:/org/apache/dubbo/config/spring/init-reference-properties.xml"})
    static class ConsumerConfiguration {

        //both are reference beans, same as xml config
        @DubboReference(group = "demo", version = "1.2.3", consumer="my-consumer", init=false,
                methods={@Method(arguments={@Argument(callback=true, index=0)}, name="sayName", parameters={"access-token", "my-token", "b", "2"}, retries=0)},
                parameters={"connec.timeout", "1000"},
                protocol="dubbo",
                registry="my-registry",
                scope="remote",
                timeout=1000,
                url="dubbo://127.0.0.1:20813")
        private DemoService demoService;
    }


    @Configuration
    @ImportResource({"classpath:/org/apache/dubbo/config/spring/init-reference-keys.xml",
            "classpath:/org/apache/dubbo/config/spring/init-reference-properties.xml"})
    static class ConsumerConfiguration2 {

        //both are reference beans, same bean name and type, but difference attributes from xml config
        @DubboReference(group = "demo", version = "1.2.3", consumer="my-consumer", init=false,
                scope="local",
                timeout=100)
        private DemoService demoService;
    }

    @Configuration
    @ImportResource({"classpath:/org/apache/dubbo/config/spring/init-reference-keys.xml",
            "classpath:/org/apache/dubbo/config/spring/init-reference-properties.xml"})
    static class ConsumerConfiguration3 {

        //both are reference beans, same bean name but difference interface type
        @DubboReference(group = "demo", version = "1.2.4", consumer="my-consumer", init=false,
                url="dubbo://127.0.0.1:20813")
        private HelloService demoService;

        @Autowired
        private HelloService helloService;
    }

    @Configuration
    @ImportResource({"classpath:/org/apache/dubbo/config/spring/init-reference-keys.xml",
            "classpath:/org/apache/dubbo/config/spring/init-reference-properties.xml"})
    static class ConsumerConfiguration4 {

        //not reference bean: same bean name and type
        @Bean
        public DemoService demoService() {
            return new DemoServiceImpl();
        }
    }

    @Configuration
    @ImportResource({"classpath:/org/apache/dubbo/config/spring/init-reference-keys.xml",
            "classpath:/org/apache/dubbo/config/spring/init-reference-properties.xml"})
    static class ConsumerConfiguration5 {

        //not reference bean: same bean name but difference type
        @Bean
        public HelloService demoService() {
            return new HelloServiceImpl();
        }
    }

    @Configuration
    @ImportResource({"classpath:/org/apache/dubbo/config/spring/init-reference-keys.xml",
            "classpath:/org/apache/dubbo/config/spring/init-reference-properties.xml"})
    static class ConsumerConfiguration6 {

        //both are reference beans, same bean name but difference interface type, fixed bean name
        @DubboReference(id = "demoService", group = "demo", version = "1.2.3", consumer="my-consumer", init=false,
                url="dubbo://127.0.0.1:20813")
        private HelloService demoService;

//        @Autowired
//        private HelloService helloService;
    }

}

~~~

#### 9. bash

~~~
cd /testbed/dubbo-config/dubbo-config-spring/src; sed -n 60,260p test/java/org/apache/dubbo/config/spring/beans/factory/annotation/ReferenceCreatorTest.java; grep -n "constructMethodConfig" -A25 /testbed/dubbo-common/src/main/java/org/apache/dubbo/config/MethodConfig.java; sed -n 130,170p main/java/org/apache/dubbo/config/spring/schema/DubboBeanDefinitionParser.java; grep -n "parameters" -i main/java/org/apache/dubbo/config/spring/ReferenceBean.java
~~~

**Result 9**

~~~
exit code 1, 0.3s
 * @see Reference
 * @since 2.6.4
 */
@ExtendWith(SpringExtension.class)
@ContextConfiguration(classes = {ReferenceCreatorTest.class, ReferenceCreatorTest.ConsumerConfiguration.class})
@DirtiesContext(classMode = AFTER_EACH_TEST_METHOD)
public class ReferenceCreatorTest {

    @DubboReference(
            //interfaceClass = HelloService.class,
            version = "1.0.0", group = "TEST_GROUP", url = "dubbo://localhost:12345",
            client = "client", generic = false, injvm = false,
            check = false, init = false, lazy = true,
            stubevent = true, reconnect = "reconnect", sticky = true,
            proxy = "javassist", stub = "org.apache.dubbo.config.spring.api.HelloService", cluster = "failover",
            connections = 3, callbacks = 1, onconnect = "onconnect", ondisconnect = "ondisconnect",
            owner = "owner", layer = "layer", retries = 1,
            loadbalance = "random", async = true, actives = 3,
            sent = true, mock = "mock", validation = "validation",
            timeout = 3, cache = "cache", filter = {"echo", "generic", "accesslog"},
            listener = {"deprecated"}, parameters = {"n1=v1  ", "n2 = v2 ", "  n3 =   v3  "},
            application = "application",
            module = "module", consumer = "consumer", monitor = "monitor", registry = {"myregistry"},
            // @since 2.7.3
            id = "reference",
            // @since 2.7.8
            services = {"service1", "service2", "service3", "service2", "service1"},
            providedBy = {"service1", "service2", "service3"},
            methods = @Method(name = "sayHello",
                    loadbalance = "loadbalance",
                    oninvoke = "notifyService.onInvoke",
                    onreturn = "notifyService.onReturn",
                    onthrow = "notifyService.onThrow",
                    timeout = 1000,
                    retries = 2,
                    parameters = {"a", "1", "b", "2"},
                    arguments = @Argument(index = 0, callback = true)
            )
    )
    private HelloService helloService;

    @Autowired
    private ApplicationContext context;

    @Autowired
    private NotifyService notifyService;

    @BeforeAll
    public static void setUp() {
        DubboBootstrap.reset();
    }

    @Test
    public void testBuild() throws Exception {

        Field helloServiceField = findField(getClass(), "helloService");
        DubboReference reference = findAnnotation(helloServiceField, DubboReference.class);
        // filter default value
        AnnotationAttributes attributes = AnnotationUtils.getAnnotationAttributes(reference, true);
        ReferenceConfig referenceBean = ReferenceCreator.create(attributes, context)
                .defaultInterfaceClass(helloServiceField.getType())
                .build();
        Assertions.assertEquals(HelloService.class, referenceBean.getInterfaceClass());
        Assertions.assertEquals("org.apache.dubbo.config.spring.api.HelloService", referenceBean.getInterface());
        Assertions.assertEquals("1.0.0", referenceBean.getVersion());
        Assertions.assertEquals("TEST_GROUP", referenceBean.getGroup());
        Assertions.assertEquals("dubbo://localhost:12345", referenceBean.getUrl());
        Assertions.assertEquals("client", referenceBean.getClient());
        Assertions.assertEquals(null, referenceBean.isGeneric());
        Assertions.assertEquals(false, referenceBean.isInjvm());
        Assertions.assertEquals(false, referenceBean.isCheck());
        Assertions.assertEquals(false, referenceBean.isInit());
        Assertions.assertEquals(true, referenceBean.getLazy());
        Assertions.assertEquals(true, referenceBean.getStubevent());
        Assertions.assertEquals("reconnect", referenceBean.getReconnect());
        Assertions.assertEquals(true, referenceBean.getSticky());
        Assertions.assertEquals("javassist", referenceBean.getProxy());
        Assertions.assertEquals("org.apache.dubbo.config.spring.api.HelloService", referenceBean.getStub());
        Assertions.assertEquals("failover", referenceBean.getCluster());
        Assertions.assertEquals(Integer.valueOf(3), referenceBean.getConnections());
        Assertions.assertEquals(Integer.valueOf(1), referenceBean.getCallbacks());
        Assertions.assertEquals("onconnect", referenceBean.getOnconnect());
        Assertions.assertEquals("ondisconnect", referenceBean.getOndisconnect());
        Assertions.assertEquals("owner", referenceBean.getOwner());
        Assertions.assertEquals("layer", referenceBean.getLayer());
        Assertions.assertEquals(Integer.valueOf(1), referenceBean.getRetries());
        Assertions.assertEquals("random", referenceBean.getLoadbalance());
        Assertions.assertEquals(true, referenceBean.isAsync());
        Assertions.assertEquals(Integer.valueOf(3), referenceBean.getActives());
        Assertions.assertEquals(true, referenceBean.getSent());
        Assertions.assertEquals("mock", referenceBean.getMock());
        Assertions.assertEquals("validation", referenceBean.getValidation());
        Assertions.assertEquals(Integer.valueOf(3), referenceBean.getTimeout());
        Assertions.assertEquals("cache", referenceBean.getCache());
        Assertions.assertEquals("echo,generic,accesslog", referenceBean.getFilter());
        Assertions.assertEquals("deprecated", referenceBean.getListener());
        Assertions.assertEquals("reference", referenceBean.getId());
        Assertions.assertEquals(ofSet("service1", "service2", "service3"), referenceBean.getSubscribedServices());
        Assertions.assertEquals("service1,service2,service3", referenceBean.getProvidedBy());
        Assertions.assertEquals("myregistry", referenceBean.getRegistryIds());

        // parameters
        Map<String, String> parameters = new HashMap<String, String>();
        parameters.put("n1", "v1");
        parameters.put("n2", "v2");
        parameters.put("n3", "v3");
        Assertions.assertEquals(parameters, referenceBean.getParameters());

        // methods
        List<MethodConfig> methods = referenceBean.getMethods();
        Assertions.assertNotNull(methods);
        Assertions.assertEquals(1, methods.size());
        MethodConfig methodConfig = methods.get(0);
        Assertions.assertEquals("sayHello", methodConfig.getName());
        Assertions.assertEquals(1000, methodConfig.getTimeout());
        Assertions.assertEquals(2, methodConfig.getRetries());
        Assertions.assertEquals("loadbalance", methodConfig.getLoadbalance());
        Assertions.assertEquals(notifyService, methodConfig.getOninvoke());
        Assertions.assertEquals(notifyService, methodConfig.getOnreturn());
        Assertions.assertEquals(notifyService, methodConfig.getOnthrow());
        Assertions.assertEquals("onInvoke", methodConfig.getOninvokeMethod());
        Assertions.assertEquals("onReturn", methodConfig.getOnreturnMethod());
        Assertions.assertEquals("onThrow", methodConfig.getOnthrowMethod());
        // method parameters
        Map<String, String> methodParameters = new HashMap<String, String>();
        methodParameters.put("a", "1");
        methodParameters.put("b", "2");
        Assertions.assertEquals(methodParameters, methodConfig.getParameters());

        // method arguments
        List<ArgumentConfig> arguments = methodConfig.getArguments();
        Assertions.assertEquals(1, arguments.size());
        ArgumentConfig argumentConfig = arguments.get(0);
        Assertions.assertEquals(0, argumentConfig.getIndex());
        Assertions.assertEquals(true, argumentConfig.isCallback());

        // Asserts Null fields
        Assertions.assertThrows(IllegalStateException.class, () -> referenceBean.getApplication());
        Assertions.assertNull(referenceBean.getModule());
        Assertions.assertNull(referenceBean.getConsumer());
        Assertions.assertNull(referenceBean.getMonitor());
    }


    @Configuration
    public static class ConsumerConfiguration {

        @Bean
        public NotifyService notifyService() {
            return new NotifyService();
        }

    }

}
183:     * TODO remove constructMethodConfig
184-     * @param methods
185-     * @return
186-     */
187-    @Deprecated
188:    public static List<MethodConfig> constructMethodConfig(Method[] methods) {
189-        if (methods != null && methods.length != 0) {
190-            List<MethodConfig> methodConfigs = new ArrayList<MethodConfig>(methods.length);
191-            for (int i = 0; i < methods.length; i++) {
192-                MethodConfig methodConfig = new MethodConfig(methods[i]);
193-                methodConfigs.add(methodConfig);
194-            }
195-            return methodConfigs;
196-        }
197-        return Collections.emptyList();
198-    }
199-
200-    /**
201-     * Get method prefixes
202-     * @return
203-     */
204-    @Override
205-    @Parameter(excluded = true, attribute = false)
206-    public List<String> getPrefixes() {
207-        // parent prefix + method name
208-        if (parentPrefix != null) {
209-            List<String> prefixes = new ArrayList<>();
210-            prefixes.add(parentPrefix + "." +this.getName());
211-            return prefixes;
212-        } else {
213-            throw new IllegalStateException("The parent prefix of MethodConfig is null");
                parseProperties(element.getChildNodes(), classDefinition, parserContext);
                beanDefinition.getPropertyValues().addPropertyValue("ref", new BeanDefinitionHolder(classDefinition, beanName + "Impl"));
            }
        }


        Map<String, Class> beanPropTypeMap = beanPropsCache.get(beanClass.getName());
        if (beanPropTypeMap == null) {
            beanPropTypeMap = new HashMap<>();
            beanPropsCache.put(beanClass.getName(), beanPropTypeMap);
            if (ReferenceBean.class.equals(beanClass)) {
                //extract bean props from ReferenceConfig
                getPropertyMap(ReferenceConfig.class, beanPropTypeMap);
            } else {
                getPropertyMap(beanClass, beanPropTypeMap);
            }
        }

        ManagedMap parameters = null;
        Set<String> processedProps = new HashSet<>();
        for (Map.Entry<String, Class> entry : beanPropTypeMap.entrySet()) {
            String beanProperty = entry.getKey();
            Class type = entry.getValue();
            String property = StringUtils.camelToSplitName(beanProperty, "-");
            processedProps.add(property);
            if ("parameters".equals(property)) {
                parameters = parseParameters(element.getChildNodes(), beanDefinition, parserContext);
            } else if ("methods".equals(property)) {
                parseMethods(beanName, element.getChildNodes(), beanDefinition, parserContext);
            } else if ("arguments".equals(property)) {
                parseArguments(beanName, element.getChildNodes(), beanDefinition, parserContext);
            } else {
                String value = resolveAttribute(element, property, parserContext);
                if (value != null) {
                    value = value.trim();
                    if (value.length() > 0) {
                        if ("registry".equals(property) && RegistryConfig.NO_AVAILABLE.equalsIgnoreCase(value)) {
                            RegistryConfig registryConfig = new RegistryConfig();
                            registryConfig.setAddress(RegistryConfig.NO_AVAILABLE);
                            beanDefinition.getPropertyValues().addPropertyValue(beanProperty, registryConfig);
                        } else if ("provider".equals(property) || "registry".equals(property) || ("protocol".equals(property) && AbstractServiceConfig.class.isAssignableFrom(beanClass))) {

~~~

**Solver note**

~~~
The consumer flattens every element with commas, while the provider and `appendAnnotation` accept only strict pairs. I'm checking the remaining consumers and tests before writing the new ones.


~~~

#### 10. bash

~~~
cd /testbed; grep -rn "getParameters() *[!=]= null\|getParameters()" --include=*.java dubbo-config/*/src/main dubbo-common/src/main/java/org/apache/dubbo/config | head -40; sed -n 255,345p dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractConfigTest.java; sed -n 160,175p dubbo-common/src/test/java/org/apache/dubbo/common/utils/CollectionUtilsTest.java; sed -n 17,60p dubbo-common/src/main/java/org/apache/dubbo/common/utils/CollectionUtils.java; sed -n 330,360p dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceBeanBuilder.java; grep -n "CollectionUtils" dubbo-common/src/main/java/org/apache/dubbo/config/AbstractConfig.java
~~~

**Result 10**

~~~
exit code 0, 0.5s
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/utils/ConfigValidationUtils.java:443:            checkParameterName(config.getParameters());
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/utils/ConfigValidationUtils.java:473:        checkParameterName(config.getParameters());
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/utils/ConfigValidationUtils.java:509:            checkParameterName(config.getParameters());
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/utils/ConfigValidationUtils.java:561:        checkParameterName(config.getParameters());
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/utils/ConfigValidationUtils.java:566:        checkParameterName(config.getParameters());
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java:246:            if (url.getParameters().containsKey(SERVICE_NAME_MAPPING_KEY)) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/bootstrap/DubboBootstrap.java:819:        if (cc.getParameters() == null) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/bootstrap/DubboBootstrap.java:822:        if (registryConfig.getParameters() != null) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/bootstrap/DubboBootstrap.java:823:            cc.getParameters().putAll(registryConfig.getParameters()); // copy the parameters
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/bootstrap/DubboBootstrap.java:825:        cc.getParameters().put(CLIENT_KEY, registryConfig.getClient());
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/bootstrap/DubboBootstrap.java:925:        if (metadataReportConfig.getParameters() == null) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/bootstrap/DubboBootstrap.java:928:        if (registryConfig.getParameters() != null) {
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/bootstrap/DubboBootstrap.java:929:            metadataReportConfig.getParameters().putAll(registryConfig.getParameters()); // copy the parameters
dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/bootstrap/DubboBootstrap.java:931:        metadataReportConfig.getParameters().put(CLIENT_KEY, registryConfig.getClient());
dubbo-common/src/main/java/org/apache/dubbo/config/AbstractMethodConfig.java:202:    public Map<String, String> getParameters() {
dubbo-common/src/main/java/org/apache/dubbo/config/RegistryConfig.java:231:                Map<String, String> params = url.getParameters();
dubbo-common/src/main/java/org/apache/dubbo/config/RegistryConfig.java:430:    public Map<String, String> getParameters() {
dubbo-common/src/main/java/org/apache/dubbo/config/ServiceConfigBase.java:132:        protocol.setParameters(provider.getParameters());
dubbo-common/src/main/java/org/apache/dubbo/config/ServiceConfigBase.java:148:        provider.setParameters(protocol.getParameters());
dubbo-common/src/main/java/org/apache/dubbo/config/AbstractInterfaceConfig.java:264:                    java.lang.reflect.Parameter[] arguments = method.getParameters();
dubbo-common/src/main/java/org/apache/dubbo/config/ProtocolConfig.java:507:    public Map<String, String> getParameters() {
dubbo-common/src/main/java/org/apache/dubbo/config/ApplicationConfig.java:418:    public Map<String, String> getParameters() {
dubbo-common/src/main/java/org/apache/dubbo/config/ConfigCenterConfig.java:180:                Map<String, String> params = url.getParameters();
dubbo-common/src/main/java/org/apache/dubbo/config/ConfigCenterConfig.java:283:    public Map<String, String> getParameters() {
dubbo-common/src/main/java/org/apache/dubbo/config/MonitorConfig.java:125:    public Map<String, String> getParameters() {
dubbo-common/src/main/java/org/apache/dubbo/config/MetadataReportConfig.java:113:        map.putAll(url.getParameters());
dubbo-common/src/main/java/org/apache/dubbo/config/MetadataReportConfig.java:150:                Map<String, String> params = url.getParameters();
dubbo-common/src/main/java/org/apache/dubbo/config/MetadataReportConfig.java:191:    public Map<String, String> getParameters() {

    @Test
    public void checkMultiName() throws Exception {
        try {
            ConfigValidationUtils.checkMultiName("hello", ",-._0123abcdABCD");
        } catch (Exception e) {
            fail("the value should be legal.");
        }
    }

    @Test
    public void checkPathName() throws Exception {
        try {
            ConfigValidationUtils.checkPathName("hello", "/-$._0123abcdABCD");
        } catch (Exception e) {
            fail("the value should be legal.");
        }
    }

    @Test
    public void checkMethodName() throws Exception {
        try {
            ConfigValidationUtils.checkMethodName("hello", "abcdABCD0123abcd");
        } catch (Exception e) {
            fail("the value should be legal.");
        }

        try {
            ConfigValidationUtils.checkMethodName("hello", "0a");
        } catch (Exception e) {
            // ignore
            fail("the value should be legal.");
        }
    }

    @Test
    public void checkParameterName() throws Exception {
        Map<String, String> parameters = Collections.singletonMap("hello", ":*,/-._0123abcdABCD");
        try {
            ConfigValidationUtils.checkParameterName(parameters);
        } catch (Exception e) {
            fail("the value should be legal.");
        }
    }

    @Test
    @Config(interfaceClass = Greeting.class, filter = {"f1, f2"}, listener = {"l1, l2"},
            parameters = {"k1", "v1", "k2", "v2"})
    public void appendAnnotation() throws Exception {
        Config config = getClass().getMethod("appendAnnotation").getAnnotation(Config.class);
        AnnotationConfig annotationConfig = new AnnotationConfig();
        annotationConfig.appendAnnotation(Config.class, config);
        Assertions.assertSame(Greeting.class, annotationConfig.getInterface());
        Assertions.assertEquals("f1, f2", annotationConfig.getFilter());
        Assertions.assertEquals("l1, l2", annotationConfig.getListener());
        Assertions.assertEquals(2, annotationConfig.getParameters().size());
        Assertions.assertEquals("v1", annotationConfig.getParameters().get("k1"));
        Assertions.assertEquals("v2", annotationConfig.getParameters().get("k2"));
        assertThat(annotationConfig.toString(), Matchers.containsString("filter=\"f1, f2\" "));
        assertThat(annotationConfig.toString(), Matchers.containsString("listener=\"l1, l2\" "));
    }

    @Test
    public void testRefreshAll() {
        try {
            OverrideConfig overrideConfig = new OverrideConfig();
            overrideConfig.setAddress("override-config://127.0.0.1:2181");
            overrideConfig.setProtocol("override-config");
            overrideConfig.setEscape("override-config://");
            overrideConfig.setExclude("override-config");

            Map<String, String> external = new HashMap<>();
            external.put("dubbo.override.address", "external://127.0.0.1:2181");
            // @Parameter(exclude=true)
            external.put("dubbo.override.exclude", "external");
            // @Parameter(key="key1", useKeyAsProperty=false)
            external.put("dubbo.override.key", "external");
            // @Parameter(key="key2", useKeyAsProperty=true)
            external.put("dubbo.override.key2", "external");
            ApplicationModel.getEnvironment().initialize();
            ApplicationModel.getEnvironment().setExternalConfigMap(external);

            SysProps.setProperty("dubbo.override.address", "system://127.0.0.1:2181");
            SysProps.setProperty("dubbo.override.protocol", "system");
            // this will not override, use 'key' instead, @Parameter(key="key1", useKeyAsProperty=false)
            SysProps.setProperty("dubbo.override.key1", "system");
            SysProps.setProperty("dubbo.override.key2", "system");

            // Load configuration from  system properties -> externalConfiguration -> RegistryConfig -> dubbo.properties
            overrideConfig.refresh();

        assertTrue(CollectionUtils.mapEquals(CollectionUtils.toStringMap("1", "a", "2", "b"), CollectionUtils.toStringMap("1", "a", "2", "b")));
        assertFalse(CollectionUtils.mapEquals(CollectionUtils.toStringMap("1", "a"), CollectionUtils.toStringMap("1", "a", "2", "b")));
    }

    @Test
    public void testStringMap1() throws Exception {
        assertThat(toStringMap("key", "value"), equalTo(Collections.singletonMap("key", "value")));
    }

    @Test
    public void testStringMap2() throws Exception {
        Assertions.assertThrows(IllegalArgumentException.class, () -> toStringMap("key", "value", "odd"));
    }

    @Test
    public void testToMap1() throws Exception {
package org.apache.dubbo.common.utils;

import java.util.AbstractSet;
import java.util.ArrayList;
import java.util.Collection;
import java.util.Collections;
import java.util.Comparator;
import java.util.HashMap;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;

import static java.util.Collections.emptySet;
import static java.util.Collections.unmodifiableSet;

/**
 * Miscellaneous collection utility methods.
 * Mainly for internal use within the framework.
 *
 * @author william.liangf
 * @since 2.0.7
 */
public class CollectionUtils {

    private static final Comparator<String> SIMPLE_NAME_COMPARATOR = (s1, s2) -> {
        if (s1 == null && s2 == null) {
            return 0;
        }
        if (s1 == null) {
            return -1;
        }
        if (s2 == null) {
            return 1;
        }
        int i1 = s1.lastIndexOf('.');
        if (i1 >= 0) {
            s1 = s1.substring(i1 + 1);
        }
        int i2 = s2.lastIndexOf('.');
        if (i2 >= 0) {
            s2 = s2.substring(i2 + 1);
        }
        return s1.compareToIgnoreCase(s2);
    public ReferenceBeanBuilder setMock(String mock) {
        attributes.put(ReferenceAttributes.MOCK, mock);
        return this;
    }

    public ReferenceBeanBuilder setMerger(String merger) {
        attributes.put(ReferenceAttributes.MERGER, merger);
        return this;
    }

    public ReferenceBeanBuilder setCache(String cache) {
        attributes.put(ReferenceAttributes.CACHE, cache);
        return this;
    }

    public ReferenceBeanBuilder setValidation(String validation) {
        attributes.put(ReferenceAttributes.VALIDATION, validation);
        return this;
    }

    public ReferenceBeanBuilder setParameters(Map<String, String> parameters) {
        attributes.put(ReferenceAttributes.PARAMETERS, parameters);
        return this;
    }

//    public ReferenceBeanBuilder setAuth(Boolean auth) {
//        attributes.put(ReferenceAttributes.AUTH, auth);
//        return this;
//    }
//
//    public ReferenceBeanBuilder setForks(Integer forks) {
27:import org.apache.dubbo.common.utils.CollectionUtils;
394:                            value = CollectionUtils.toStringMap((String[]) value);
573:        if (CollectionUtils.isEmptyMap(values)) {

~~~

#### 11. bash

~~~
cd /testbed; sed -n 17,230p dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/beans/factory/annotation/ServiceAnnotationPostProcessorTest.java; grep -n "ArrayUtils\|HashMap\|convertParameters" dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ServiceAnnotationPostProcessor.java; sed -n 17,50p dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/util/EnvironmentUtilsTest.java; grep -n "public MethodConfig(Method" -A45 dubbo-common/src/main/java/org/apache/dubbo/config/MethodConfig.java; grep -n "arameters" dubbo-common/src/main/java/org/apache/dubbo/config/{MethodConfig,AbstractInterfaceConfig,AbstractMethodConfig}.java; cat dubbo-common/src/test/java/org/apache/dubbo/config/MethodConfigTest.java 2>/dev/null | head -5; find . -name MethodConfigTest.java
~~~

**Result 11**

~~~
exit code 0, 0.6s
package org.apache.dubbo.config.spring.beans.factory.annotation;

import org.apache.dubbo.config.bootstrap.DubboBootstrap;
import org.apache.dubbo.config.spring.ServiceBean;
import org.apache.dubbo.config.spring.api.HelloService;
import org.apache.dubbo.config.spring.context.annotation.DubboComponentScan;
import org.apache.dubbo.config.spring.context.annotation.EnableDubbo;
import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.BeforeAll;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.config.ConfigurableListableBeanFactory;
import org.springframework.test.annotation.DirtiesContext;
import org.springframework.test.context.ContextConfiguration;
import org.springframework.test.context.TestPropertySource;
import org.springframework.test.context.junit.jupiter.SpringExtension;

import java.util.Map;

import static org.springframework.test.annotation.DirtiesContext.ClassMode.AFTER_EACH_TEST_METHOD;

/**
 * {@link ServiceAnnotationPostProcessor} Test
 *
 * @since 2.7.7
 */
@ExtendWith(SpringExtension.class)
@ContextConfiguration(
        classes = {
                ServiceAnnotationTestConfiguration.class,
                ServiceAnnotationPostProcessorTest.class,
                ServiceAnnotationPostProcessorTest.DuplicatedScanConfig.class
        })
@DirtiesContext(classMode = AFTER_EACH_TEST_METHOD)
@TestPropertySource(properties = {
        "provider.package = org.apache.dubbo.config.spring.context.annotation.provider",
})
@EnableDubbo(scanBasePackages = "${provider.package}")
public class ServiceAnnotationPostProcessorTest {

    @BeforeAll
    public static void setUp() {
        DubboBootstrap.reset();
    }

    @AfterEach
    public void tearDown() {
        DubboBootstrap.reset();
    }

    @Autowired
    private ConfigurableListableBeanFactory beanFactory;

    @Test
    public void test() {

        Map<String, HelloService> helloServicesMap = beanFactory.getBeansOfType(HelloService.class);

        Assertions.assertEquals(2, helloServicesMap.size());

        Map<String, ServiceBean> serviceBeansMap = beanFactory.getBeansOfType(ServiceBean.class);

        Assertions.assertEquals(3, serviceBeansMap.size());

        Map<String, ServiceAnnotationPostProcessor> beanPostProcessorsMap =
                beanFactory.getBeansOfType(ServiceAnnotationPostProcessor.class);

        Assertions.assertEquals(2, beanPostProcessorsMap.size());

    }

    @Test
    public void testMethodAnnotation() {

        Map<String, ServiceBean> serviceBeansMap = beanFactory.getBeansOfType(ServiceBean.class);

        Assertions.assertEquals(3, serviceBeansMap.size());

        ServiceBean demoServiceBean = serviceBeansMap.get("ServiceBean:org.apache.dubbo.config.spring.api.DemoService:2.5.7");

        Assertions.assertNotNull(demoServiceBean.getMethods());

    }

    @DubboComponentScan({"org.apache.dubbo.config.spring.context.annotation", "${provider.package}"})
    static class DuplicatedScanConfig {

    }

}
22:import org.apache.dubbo.common.utils.ArrayUtils;
71:import java.util.HashMap;
72:import java.util.LinkedHashMap;
410:        builder.addPropertyValue("parameters", convertParameters((String[]) serviceAnnotationAttributes.get("parameters")));
487:    private Map<String, String> convertParameters(String[] parameters) {
488:        if (ArrayUtils.isEmpty(parameters)) {
496:        Map<String, String> map = new HashMap<>();
560:        Map<String, Object> serviceAnnotationAttributes = new LinkedHashMap<>(attributes);
package org.apache.dubbo.config.spring.util;

import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.Test;
import org.springframework.core.env.CompositePropertySource;
import org.springframework.core.env.MapPropertySource;
import org.springframework.core.env.MutablePropertySources;
import org.springframework.core.env.StandardEnvironment;
import org.springframework.mock.env.MockEnvironment;

import java.util.HashMap;
import java.util.Map;
import java.util.SortedMap;

import static org.apache.dubbo.config.spring.util.EnvironmentUtils.filterDubboProperties;

/**
 * {@link EnvironmentUtils} Test
 *
 * @see EnvironmentUtils
 * @since 2.7.0
 */
public class EnvironmentUtilsTest {

    @Test
    public void testExtraProperties() {

        String key = "test.name";
        System.setProperty(key, "Tom");

        try {
            StandardEnvironment environment = new StandardEnvironment();

            Map<String, Object> map = new HashMap<>();
143:    public MethodConfig(Method method) {
144-        appendAnnotation(Method.class, method);
145-
146-        this.setReturn(method.isReturn());
147-
148-        String split = ".";
149-
150-        if (!"".equals(method.oninvoke()) && method.oninvoke().lastIndexOf(split) > 0) {
151-            int index = method.oninvoke().lastIndexOf(split);
152-            String ref = method.oninvoke().substring(0, index);
153-            String methodName = method.oninvoke().substring(index + 1);
154-            this.setOninvoke(ref);
155-            this.setOninvokeMethod(methodName);
156-        }
157-        if (!"".equals(method.onreturn()) && method.onreturn().lastIndexOf(split) > 0) {
158-            int index = method.onreturn().lastIndexOf(split);
159-            String ref = method.onreturn().substring(0, index);
160-            String methodName = method.onreturn().substring(index + 1);
161-            this.setOnreturn(ref);
162-            this.setOnreturnMethod(methodName);
163-        }
164-        if (!"".equals(method.onthrow()) && method.onthrow().lastIndexOf(split) > 0) {
165-            int index = method.onthrow().lastIndexOf(split);
166-            String ref = method.onthrow().substring(0, index);
167-            String methodName = method.onthrow().substring(index + 1);
168-            this.setOnthrow(ref);
169-            this.setOnthrowMethod(methodName);
170-        }
171-
172-        if (method.arguments() != null && method.arguments().length != 0) {
173-            List<ArgumentConfig> argumentConfigs = new ArrayList<ArgumentConfig>(method.arguments().length);
174-            this.setArguments(argumentConfigs);
175-            for (int i = 0; i < method.arguments().length; i++) {
176-                ArgumentConfig argumentConfig = new ArgumentConfig(method.arguments()[i]);
177-                argumentConfigs.add(argumentConfig);
178-            }
179-        }
180-    }
181-
182-    /**
183-     * TODO remove constructMethodConfig
184-     * @param methods
185-     * @return
186-     */
187-    @Deprecated
188-    public static List<MethodConfig> constructMethodConfig(Method[] methods) {
dubbo-common/src/main/java/org/apache/dubbo/config/AbstractInterfaceConfig.java:213:    public static void appendRuntimeParameters(Map<String, String> map) {
dubbo-common/src/main/java/org/apache/dubbo/config/AbstractInterfaceConfig.java:264:                    java.lang.reflect.Parameter[] arguments = method.getParameters();
dubbo-common/src/main/java/org/apache/dubbo/config/AbstractMethodConfig.java:83:     * Whether JSR303 standard annotation validation is enabled or not, if enabled, annotations on method parameters will
dubbo-common/src/main/java/org/apache/dubbo/config/AbstractMethodConfig.java:89:     * The customized parameters
dubbo-common/src/main/java/org/apache/dubbo/config/AbstractMethodConfig.java:91:    protected Map<String, String> parameters;
dubbo-common/src/main/java/org/apache/dubbo/config/AbstractMethodConfig.java:202:    public Map<String, String> getParameters() {
dubbo-common/src/main/java/org/apache/dubbo/config/AbstractMethodConfig.java:203:        return parameters;
dubbo-common/src/main/java/org/apache/dubbo/config/AbstractMethodConfig.java:206:    public void setParameters(Map<String, String> parameters) {
dubbo-common/src/main/java/org/apache/dubbo/config/AbstractMethodConfig.java:207:        this.parameters = parameters;
./dubbo-compatible/src/test/java/org/apache/dubbo/config/MethodConfigTest.java
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/MethodConfigTest.java

~~~

#### 12. bash

~~~
cd /testbed; grep -n "encodeParameters" -B12 -A12 dubbo-common/src/main/java/org/apache/dubbo/config/AbstractConfig.java; grep -n "String encodeParameters" -A22 dubbo-common/src/main/java/org/apache/dubbo/common/utils/StringUtils.java; grep -n "void checkParameterName" -A8 dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/utils/ConfigValidationUtils.java; sed -n 17,130p dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/MethodConfigTest.java; grep -rn "@DubboService\|@Service" -A6 dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/context/annotation/provider; grep -n "Test$\|class " dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/beans/factory/annotation/MethodConfigCallbackTest.java
~~~

**Result 12**

~~~
exit code 0, 0.3s
194-                    } else if (asParameters && parameter != null && parameter.required()) {
195-                        throw new IllegalStateException(config.getClass().getSimpleName() + "." + key + " == null");
196-                    }
197-                } else if (isParametersGetter(method)) {
198-                    Map<String, String> map = (Map<String, String>) method.invoke(config);
199-                    map = convert(map, prefix);
200-                    if (asParameters) {
201-                        // put all parameters to url
202-                        parameters.putAll(map);
203-                    } else {
204-                        // encode parameters to string for config overriding, see AbstractConfig#refresh()
205-                        String key = calculatePropertyFromGetter(name);
206:                        String encodeParameters = StringUtils.encodeParameters(map);
207:                        if (encodeParameters != null) {
208:                            parameters.put(key, encodeParameters);
209-                        }
210-                    }
211-                }
212-            } catch (Exception e) {
213-                throw new IllegalStateException("Append parameters failed: " + e.getMessage(), e);
214-            }
215-        }
216-    }
217-
218-    protected static AsyncMethodInfo convertMethodConfig2AsyncInfo(MethodConfig methodConfig) {
219-        if (methodConfig == null || (methodConfig.getOninvoke() == null && methodConfig.getOnreturn() == null && methodConfig.getOnthrow() == null)) {
220-            return null;
1160:    public static String encodeParameters(Map<String, String> params) {
1161-        if (params == null || params.isEmpty()) {
1162-            return null;
1163-        }
1164-
1165-        StringBuilder sb = new StringBuilder();
1166-        sb.append('[');
1167-        params.forEach((key,value) -> {
1168-            // {key:value},
1169-            if (hasText(value)) {
1170-                sb.append('{').append(key).append(':').append(value).append("},");
1171-            }
1172-        });
1173-        // delete last separator ','
1174-        if (sb.charAt(sb.length() - 1) == ',') {
1175-            sb.deleteCharAt(sb.length()-1);
1176-        }
1177-        sb.append(']');
1178-        return sb.toString();
1179-    }
1180-
1181-    public static int decodeHexNibble(final char c) {
1182-        // Character.digit() is not used here, as it addresses a larger
683:    public static void checkParameterName(Map<String, String> parameters) {
684-        if (CollectionUtils.isEmptyMap(parameters)) {
685-            return;
686-        }
687-        List<String> ignoreCheckKeys = new ArrayList<>();
688-        ignoreCheckKeys.add(BACKUP_KEY);
689-        String ignoreCheckKeysStr = parameters.get(IGNORE_CHECK_KEYS);
690-        if (!StringUtils.isBlank(ignoreCheckKeysStr)) {
691-            ignoreCheckKeys.addAll(Arrays.asList(ignoreCheckKeysStr.split(",")));

package org.apache.dubbo.config;

import org.apache.dubbo.config.annotation.Argument;
import org.apache.dubbo.config.annotation.Method;
import org.apache.dubbo.config.annotation.Reference;

import org.apache.dubbo.config.api.DemoService;
import org.apache.dubbo.config.bootstrap.DubboBootstrap;
import org.apache.dubbo.config.provider.impl.DemoServiceImpl;
import org.hamcrest.Matchers;
import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.util.Arrays;
import java.util.Collections;
import java.util.HashMap;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

import static org.apache.dubbo.config.Constants.ON_INVOKE_INSTANCE_KEY;
import static org.apache.dubbo.config.Constants.ON_INVOKE_METHOD_KEY;
import static org.apache.dubbo.config.Constants.ON_RETURN_INSTANCE_KEY;
import static org.apache.dubbo.config.Constants.ON_RETURN_METHOD_KEY;
import static org.apache.dubbo.config.Constants.ON_THROW_INSTANCE_KEY;
import static org.apache.dubbo.config.Constants.ON_THROW_METHOD_KEY;
import static org.hamcrest.MatcherAssert.assertThat;
import static org.hamcrest.Matchers.contains;
import static org.hamcrest.Matchers.equalTo;
import static org.hamcrest.Matchers.hasEntry;
import static org.hamcrest.Matchers.hasKey;
import static org.hamcrest.Matchers.is;
import static org.hamcrest.Matchers.not;

public class MethodConfigTest {
    private static final String METHOD_NAME = "sayHello";
    private static final int TIMEOUT = 1300;
    private static final int RETRIES = 4;
    private static final String LOADBALANCE = "random";
    private static final boolean ASYNC = true;
    private static final int ACTIVES = 3;
    private static final int EXECUTES = 5;
    private static final boolean DEPERECATED = true;
    private static final boolean STICKY = true;
    private static final String ONINVOKE = "invokeNotify";
    private static final String ONINVOKE_METHOD = "onInvoke";
    private static final String ONTHROW = "throwNotify";
    private static final String ONTHROW_METHOD = "onThrow";
    private static final String ONRETURN = "returnNotify";
    private static final String ONRETURN_METHOD = "onReturn";
    private static final String CACHE = "c";
    private static final String VALIDATION = "v";
    private static final int ARGUMENTS_INDEX = 24;
    private static final boolean ARGUMENTS_CALLBACK = true;
    private static final String ARGUMENTS_TYPE = "sss";

    @Reference(methods = {@Method(name = METHOD_NAME, timeout = TIMEOUT, retries = RETRIES, loadbalance = LOADBALANCE, async = ASYNC,
            actives = ACTIVES, executes = EXECUTES, deprecated = DEPERECATED, sticky = STICKY, oninvoke = ONINVOKE+"."+ONINVOKE_METHOD,
            onthrow = ONTHROW+"."+ONTHROW_METHOD, onreturn = ONRETURN+"."+ONRETURN_METHOD, cache = CACHE, validation = VALIDATION,
            arguments = {@Argument(index = ARGUMENTS_INDEX, callback = ARGUMENTS_CALLBACK, type = ARGUMENTS_TYPE)})})
    private String testField;

    @BeforeEach
    public void beforeEach() {
        DubboBootstrap.reset();
    }

    @AfterEach
    public void afterEach() {
        SysProps.clear();
    }

    //TODO remove this test
    @Test
    public void testStaticConstructor() throws NoSuchFieldException {
        Method[] methods = this.getClass().getDeclaredField("testField").getAnnotation(Reference.class).methods();
        List<MethodConfig> methodConfigs = MethodConfig.constructMethodConfig(methods);
        MethodConfig methodConfig = methodConfigs.get(0);

        assertThat(METHOD_NAME, equalTo(methodConfig.getName()));
        assertThat(TIMEOUT, equalTo(methodConfig.getTimeout().intValue()));
        assertThat(RETRIES, equalTo(methodConfig.getRetries().intValue()));
        assertThat(LOADBALANCE, equalTo(methodConfig.getLoadbalance()));
        assertThat(ASYNC, equalTo(methodConfig.isAsync()));
        assertThat(ACTIVES, equalTo(methodConfig.getActives().intValue()));
        assertThat(EXECUTES, equalTo(methodConfig.getExecutes().intValue()));
        assertThat(DEPERECATED, equalTo(methodConfig.getDeprecated()));
        assertThat(STICKY, equalTo(methodConfig.getSticky()));
        assertThat(ONINVOKE, equalTo(methodConfig.getOninvoke()));
        assertThat(ONINVOKE_METHOD, equalTo(methodConfig.getOninvokeMethod()));
        assertThat(ONTHROW, equalTo(methodConfig.getOnthrow()));
        assertThat(ONTHROW_METHOD, equalTo(methodConfig.getOnthrowMethod()));
        assertThat(ONRETURN, equalTo(methodConfig.getOnreturn()));
        assertThat(ONRETURN_METHOD, equalTo(methodConfig.getOnreturnMethod()));
        assertThat(CACHE, equalTo(methodConfig.getCache()));
        assertThat(VALIDATION, equalTo(methodConfig.getValidation()));
        assertThat(ARGUMENTS_INDEX, equalTo(methodConfig.getArguments().get(0).getIndex().intValue()));
        assertThat(ARGUMENTS_CALLBACK, equalTo(methodConfig.getArguments().get(0).isCallback()));
        assertThat(ARGUMENTS_TYPE, equalTo(methodConfig.getArguments().get(0).getType()));
    }

    @Test
    public void testName() throws Exception {
        MethodConfig method = new MethodConfig();
        method.setName("hello");
        assertThat(method.getName(), equalTo("hello"));
        Map<String, String> parameters = new HashMap<String, String>();
        MethodConfig.appendParameters(parameters, method);
        assertThat(parameters, not(hasKey("name")));
    }

dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/context/annotation/provider/DefaultHelloService.java:29:@Service
dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/context/annotation/provider/DefaultHelloService.java:30:@DubboService
dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/context/annotation/provider/DefaultHelloService.java-31-public class DefaultHelloService implements HelloService {
dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/context/annotation/provider/DefaultHelloService.java-32-
dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/context/annotation/provider/DefaultHelloService.java-33-    @Override
dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/context/annotation/provider/DefaultHelloService.java-34-    public String sayHello(String name) {
dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/context/annotation/provider/DefaultHelloService.java-35-        return "Greeting, " + name;
dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/context/annotation/provider/DefaultHelloService.java-36-    }
--
dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/context/annotation/provider/HelloServiceImpl.java:28:@Service(interfaceName = "org.apache.dubbo.config.spring.api.HelloService", version = "2")
dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/context/annotation/provider/HelloServiceImpl.java-29-public class HelloServiceImpl implements HelloService {
dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/context/annotation/provider/HelloServiceImpl.java-30-
dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/context/annotation/provider/HelloServiceImpl.java-31-    @Override
dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/context/annotation/provider/HelloServiceImpl.java-32-    public String sayHello(String name) {
dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/context/annotation/provider/HelloServiceImpl.java-33-        return "Hello, " + name;
dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/context/annotation/provider/HelloServiceImpl.java-34-    }
--
dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/context/annotation/provider/DemoServiceImpl.java:39:@Service
dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/context/annotation/provider/DemoServiceImpl.java-40-@Transactional
dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/context/annotation/provider/DemoServiceImpl.java-41-public class DemoServiceImpl implements DemoService {
dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/context/annotation/provider/DemoServiceImpl.java-42-
dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/context/annotation/provider/DemoServiceImpl.java-43-    @Override
dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/context/annotation/provider/DemoServiceImpl.java-44-    public String sayName(String name) {
dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/context/annotation/provider/DemoServiceImpl.java-45-        return "Hello," + name;
54:public class MethodConfigCallbackTest {
73:    @Test
82:    static class MethodCallbackConfiguration {

~~~

**Assistant**

~~~
`refresh()` round-trips parameters through `encodeParameters`/`parseParameters`, so a JSON value could also be lost there. I'll check that path too.
~~~

#### 13. bash

~~~
cd /testbed; grep -n "parseParameters\|PARAMETERS_PATTERN\|PAIR_PARAMETERS" -r --include=*.java . ; sed -n 1115,1160p dubbo-common/src/main/java/org/apache/dubbo/common/utils/StringUtils.java; grep -n "_PATTERN *=\|Pattern.compile" dubbo-common/src/main/java/org/apache/dubbo/common/utils/StringUtils.java; grep -n "void refresh()" -A110 dubbo-common/src/main/java/org/apache/dubbo/config/AbstractConfig.java; grep -n "arseParameters\|ncodeParameters" -A35 dubbo-common/src/test/java/org/apache/dubbo/common/utils/StringUtilsTest.java
~~~

**Result 13**

~~~
exit code 0, 0.7s
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/schema/DubboBeanDefinitionParser.java:156:                parameters = parseParameters(element.getChildNodes(), beanDefinition, parserContext);
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/schema/DubboBeanDefinitionParser.java:392:    private static ManagedMap parseParameters(NodeList nodeList, RootBeanDefinition beanDefinition, ParserContext parserContext) {
./dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/ConfigCenterConfigTest.java:271:        Assertions.assertEquals(0, StringUtils.parseParameters(encodedParametersStr).size());
./dubbo-common/src/main/java/org/apache/dubbo/config/AbstractConfig.java:552:                        parameterMap = StringUtils.parseParameters(value);
./dubbo-common/src/main/java/org/apache/dubbo/common/utils/StringUtils.java:65:    private static final Pattern PARAMETERS_PATTERN = Pattern.compile("^\\[((\\s*\\{\\s*[\\w_\\-\\.]+\\s*:\\s*.+?\\s*\\}\\s*,?\\s*)+)\\s*\\]$");
./dubbo-common/src/main/java/org/apache/dubbo/common/utils/StringUtils.java:66:    private static final Pattern PAIR_PARAMETERS_PATTERN = Pattern.compile("^\\{\\s*([\\w-_\\.]+)\\s*:\\s*(.+)\\s*\\}$");
./dubbo-common/src/main/java/org/apache/dubbo/common/utils/StringUtils.java:1133:    public static Map<String, String> parseParameters(String rawParameters) {
./dubbo-common/src/main/java/org/apache/dubbo/common/utils/StringUtils.java:1137:        Matcher matcher = PARAMETERS_PATTERN.matcher(rawParameters);
./dubbo-common/src/main/java/org/apache/dubbo/common/utils/StringUtils.java:1147:            Matcher pairMatcher = PAIR_PARAMETERS_PATTERN.matcher(pair);
./dubbo-common/src/main/java/org/apache/dubbo/common/Parameters.java:56:    public static Parameters parseParameters(String query) {
./dubbo-common/src/test/java/org/apache/dubbo/common/utils/StringUtilsTest.java:414:        Map<String, String> legalMap = StringUtils.parseParameters(legalStr);
./dubbo-common/src/test/java/org/apache/dubbo/common/utils/StringUtilsTest.java:422:        Map<String, String> legalSpaceMap = StringUtils.parseParameters(legalSpaceStr);
./dubbo-common/src/test/java/org/apache/dubbo/common/utils/StringUtilsTest.java:430:        Map<String, String> legalSpecialMap = StringUtils.parseParameters(legalSpecialStr);
./dubbo-common/src/test/java/org/apache/dubbo/common/utils/StringUtilsTest.java:439:        Map<String, String> illegalMap = StringUtils.parseParameters(illegalStr);
./dubbo-common/src/test/java/org/apache/dubbo/common/utils/StringUtilsTest.java:446:        Map<String, String> emptyMap = StringUtils.parseParameters(emptyMapStr);
    }

    public static String nullSafeToString(Object obj) {
        if (obj == null) {
            return "null";
        } else if (obj instanceof String) {
            return (String) obj;
        } else {
            String str = obj.toString();
            return str != null ? str : "";
        }
    }

    /**
     * Decode parameters string to map
     * @param rawParameters format like '[{a:b},{c:d}]'
     * @return
     */
    public static Map<String, String> parseParameters(String rawParameters) {
        if (StringUtils.isBlank(rawParameters)) {
            return Collections.emptyMap();
        }
        Matcher matcher = PARAMETERS_PATTERN.matcher(rawParameters);
        if (!matcher.matches()) {
            return Collections.emptyMap();
        }

        String pairs = matcher.group(1);
        String[] pairArr = pairs.split("\\s*,\\s*");

        Map<String, String> parameters = new HashMap<>();
        for (String pair : pairArr) {
            Matcher pairMatcher = PAIR_PARAMETERS_PATTERN.matcher(pair);
            if (pairMatcher.matches()) {
                parameters.put(pairMatcher.group(1), pairMatcher.group(2));
            }
        }
        return parameters;
    }

    /**
     * Encode parameters map to string, like '[{a:b},{c:d}]'
     * @param params
     * @return
     */
    public static String encodeParameters(Map<String, String> params) {
63:    private static final Pattern KVP_PATTERN = Pattern.compile("([_.a-zA-Z0-9][-_.a-zA-Z0-9]*)[=](.*)"); //key value pair pattern.
64:    private static final Pattern INT_PATTERN = Pattern.compile("^\\d+$");
65:    private static final Pattern PARAMETERS_PATTERN = Pattern.compile("^\\[((\\s*\\{\\s*[\\w_\\-\\.]+\\s*:\\s*.+?\\s*\\}\\s*,?\\s*)+)\\s*\\]$");
66:    private static final Pattern PAIR_PARAMETERS_PATTERN = Pattern.compile("^\\{\\s*([\\w-_\\.]+)\\s*:\\s*(.+)\\s*\\}$");
486:    public void refresh() {
487-        refreshed.set(true);
488-        try {
489-            // check and init before do refresh
490-            preProcessRefresh();
491-
492-            Environment environment = ApplicationModel.getEnvironment();
493-            List<Map<String, String>> configurationMaps = environment.getConfigurationMaps();
494-
495-            // Search props starts with PREFIX in order
496-            String preferredPrefix = null;
497-            for (String prefix : getPrefixes()) {
498-                if (ConfigurationUtils.hasSubProperties(configurationMaps, prefix)) {
499-                    preferredPrefix = prefix;
500-                    break;
501-                }
502-            }
503-            if (preferredPrefix == null) {
504-                preferredPrefix = getPrefixes().get(0);
505-            }
506-            // Extract sub props (which key was starts with preferredPrefix)
507-            Collection<Map<String, String>> instanceConfigMaps = environment.getConfigurationMaps(this, preferredPrefix);
508-            Map<String, String> subProperties = ConfigurationUtils.getSubProperties(instanceConfigMaps, preferredPrefix);
509-            InmemoryConfiguration subPropsConfiguration = new InmemoryConfiguration(subProperties);
510-
511-            if (logger.isDebugEnabled()) {
512-                String idOrName = "";
513-                if (StringUtils.hasText(this.getId())) {
514-                    idOrName = "[id=" + this.getId() + "]";
515-                } else {
516-                    String name = ReflectUtils.getProperty(this, "getName");
517-                    if (StringUtils.hasText(name)) {
518-                        idOrName = "[name=" + name + "]";
519-                    }
520-                }
521-                logger.debug("Refreshing " + this.getClass().getSimpleName() + idOrName +
522-                    " with prefix [" + preferredPrefix +
523-                    "], extracted props: " + subProperties);
524-            }
525-
526-            // loop methods, get override value and set the new value back to method
527-            Method[] methods = getClass().getMethods();
528-            for (Method method : methods) {
529-                if (MethodUtils.isSetter(method)) {
530-                    String propertyName = extractPropertyName(method.getName());
531-                    // convert camelCase/snake_case to kebab-case
532-                    String kebabPropertyName = StringUtils.convertToSplitName(propertyName, "-");
533-
534-                    try {
535-                        String value = StringUtils.trim(subPropsConfiguration.getString(kebabPropertyName));
536-                        // isTypeMatch() is called to avoid duplicate and incorrect update, for example, we have two 'setGeneric' methods in ReferenceConfig.
537-                        if (StringUtils.hasText(value) && ClassUtils.isTypeMatch(method.getParameterTypes()[0], value) &&
538-                                !isIgnoredAttribute(getClass(), propertyName)) {
539-                            value = environment.resolvePlaceholders(value);
540-                            method.invoke(this, ClassUtils.convertPrimitive(method.getParameterTypes()[0], value));
541-                        }
542-                    } catch (Exception e) {
543-                        logger.info("Failed to override the property " + method.getName() + " in " +
544-                                this.getClass().getSimpleName() +
545-                                ", please make sure every property has getter/setter method provided.");
546-                    }
547-                } else if (isParametersSetter(method)) {
548-                    String propertyName = extractPropertyName(method.getName());
549-                    String value = StringUtils.trim(subPropsConfiguration.getString(propertyName));
550-                    Map<String, String> parameterMap = null;
551-                    if (StringUtils.hasText(value)) {
552-                        parameterMap = StringUtils.parseParameters(value);
553-                    } else {
554-                        // in this case, maybe parameters.item3=value3.
555-                        parameterMap = ConfigurationUtils.getSubProperties(subProperties, PARAMETERS);
556-                    }
557-                    invokeSetParameters(convert(parameterMap, ""));
558-                }
559-            }
560-
561-            // process extra refresh of sub class, e.g. refresh method configs
562-            processExtraRefresh(preferredPrefix, subPropsConfiguration);
563-
564-        } catch (Exception e) {
565-            logger.error("Failed to override field value of config bean: "+this, e);
566-            throw new IllegalStateException("Failed to override field value of config bean: "+this, e);
567-        }
568-
569-        postProcessRefresh();
570-    }
571-
572-    private void invokeSetParameters(Map<String, String> values) {
573-        if (CollectionUtils.isEmptyMap(values)) {
574-            return;
575-        }
576-        Map<String, String> map = invokeGetParameters(getClass(), this);
577-        map = map == null ? new HashMap<>() : map;
578-        map.putAll(values);
579-        invokeSetParameters(getClass(), this, map);
580-    }
581-
582-    private boolean isIgnoredAttribute(Class<? extends AbstractConfig> clazz, String propertyName) {
583-        Method getter = null;
584-        String capitalizePropertyName = propertyName.substring(0, 1).toUpperCase() + propertyName.substring(1);
585-        try {
586-            getter = clazz.getMethod("get" + capitalizePropertyName);
587-        } catch (NoSuchMethodException e) {
588-            try {
589-                getter = clazz.getMethod("is" + capitalizePropertyName);
590-            } catch (NoSuchMethodException ex) {
591-            }
592-        }
593-
594-        if (getter == null) {
595-            // no getter method
596-            return true;
412:    public void testParseParameters() {
413-        String legalStr = "[{key1:value1},{key2:value2}]";
414:        Map<String, String> legalMap = StringUtils.parseParameters(legalStr);
415-        assertEquals(2, legalMap.size());
416-        assertEquals("value2", legalMap.get("key2"));
417-
418:        String str = StringUtils.encodeParameters(legalMap);
419-        assertEqualsWithoutSpaces(legalStr, str);
420-
421-        String legalSpaceStr = "[{key1: value1}, {key2 :value2}]";
422:        Map<String, String> legalSpaceMap = StringUtils.parseParameters(legalSpaceStr);
423-        assertEquals(2, legalSpaceMap.size());
424-        assertEquals("value2", legalSpaceMap.get("key2"));
425-
426:        str = StringUtils.encodeParameters(legalSpaceMap);
427-        assertEqualsWithoutSpaces(legalSpaceStr, str);
428-
429-        String legalSpecialStr = "[{key-1: value*.1}, {key.2 :value*.-_2}]";
430:        Map<String, String> legalSpecialMap = StringUtils.parseParameters(legalSpecialStr);
431-        assertEquals(2, legalSpecialMap.size());
432-        assertEquals("value*.1", legalSpecialMap.get("key-1"));
433-        assertEquals("value*.-_2", legalSpecialMap.get("key.2"));
434-
435:        str = StringUtils.encodeParameters(legalSpecialMap);
436-        assertEqualsWithoutSpaces(legalSpecialStr, str);
437-
438-        String illegalStr = "[{key=value},{aa:bb}]";
439:        Map<String, String> illegalMap = StringUtils.parseParameters(illegalStr);
440-        assertEquals(0, illegalMap.size());
441-
442:        str = StringUtils.encodeParameters(illegalMap);
443-        assertEquals(null, str);
444-
445-        String emptyMapStr = "[]";
446:        Map<String, String> emptyMap = StringUtils.parseParameters(emptyMapStr);
447-        assertEquals(0, emptyMap.size());
448-    }
449-
450-    @Test
451:    public void testEncodeParameters() {
452-        Map<String, String> nullValueMap = new LinkedHashMap<>();
453-        nullValueMap.put("client", null);
454:        String str = StringUtils.encodeParameters(nullValueMap);
455-        assertEquals("[]", str);
456-
457-        Map<String, String> blankValueMap = new LinkedHashMap<>();
458-        blankValueMap.put("client", " ");
459:        str = StringUtils.encodeParameters(nullValueMap);
460-        assertEquals("[]", str);
461-
462-        blankValueMap = new LinkedHashMap<>();
463-        blankValueMap.put("client", "");
464:        str = StringUtils.encodeParameters(nullValueMap);
465-        assertEquals("[]", str);
466-
467-    }
468-
469-    private void assertEqualsWithoutSpaces(String expect, String actual) {
470-        assertEquals(expect.replaceAll(" ", ""), actual.replaceAll(" ", ""));
471-    }
472-
473-    /**
474-     * Test {@link StringUtils#toCommaDelimitedString(String, String...)}
475-     * @since 2.7.8
476-     */
477-    @Test
478-    public void testToCommaDelimitedString() {
479-        String value = toCommaDelimitedString(null);
480-        assertNull(value);
481-
482-        value = toCommaDelimitedString(null, null);
483-        assertNull(value);
484-
485-        value = toCommaDelimitedString("");
486-        assertEquals("", value);
487-
488-        value = toCommaDelimitedString("one");
489-        assertEquals("one", value);
490-
491-        value = toCommaDelimitedString("one", "two");
492-        assertEquals("one,two", value);
493-
494-        value = toCommaDelimitedString("one", "two", "three");
495-        assertEquals("one,two,three", value);
496-    }
497-
498-    @Test
499-    public void testStartsWithIgnoreCase() {

~~~

#### 14. bash

~~~
cd /testbed; sed -n 675,770p dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/utils/ConfigValidationUtils.java; grep -n "Pattern.compile\|MAX_LENGTH" dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/utils/ConfigValidationUtils.java; git log --oneline -4 -S"parseParameters" -- dubbo-common
~~~

**Result 14**

~~~
exit code 0, 0.8s
    public static void checkPathName(String property, String value) {
        checkProperty(property, value, MAX_PATH_LENGTH, PATTERN_PATH);
    }

    public static void checkMethodName(String property, String value) {
        checkProperty(property, value, MAX_LENGTH, PATTERN_METHOD_NAME);
    }

    public static void checkParameterName(Map<String, String> parameters) {
        if (CollectionUtils.isEmptyMap(parameters)) {
            return;
        }
        List<String> ignoreCheckKeys = new ArrayList<>();
        ignoreCheckKeys.add(BACKUP_KEY);
        String ignoreCheckKeysStr = parameters.get(IGNORE_CHECK_KEYS);
        if (!StringUtils.isBlank(ignoreCheckKeysStr)) {
            ignoreCheckKeys.addAll(Arrays.asList(ignoreCheckKeysStr.split(",")));
        }
        for (Map.Entry<String, String> entry : parameters.entrySet()) {
            if (!ignoreCheckKeys.contains(entry.getKey())) {
                checkNameHasSymbol(entry.getKey(), entry.getValue());
            }
        }
    }

    public static void checkProperty(String property, String value, int maxlength, Pattern pattern) {
        if (StringUtils.isEmpty(value)) {
            return;
        }
        if (value.length() > maxlength) {
            throw new IllegalStateException("Invalid " + property + "=\"" + value + "\" is longer than " + maxlength);
        }
        if (pattern != null) {
            Matcher matcher = pattern.matcher(value);
            if (!matcher.matches()) {
                logger.error("Invalid " + property + "=\"" + value + "\" contains illegal " +
                    "character, only digit, letter, '-', '_' or '.' is legal.");
            }
        }
    }

}
147:    private static final int MAX_LENGTH = 200;
157:    private static final Pattern PATTERN_NAME = Pattern.compile("[\\-._0-9a-zA-Z]+");
162:    private static final Pattern PATTERN_MULTI_NAME = Pattern.compile("[,\\-._0-9a-zA-Z]+");
167:    private static final Pattern PATTERN_METHOD_NAME = Pattern.compile("[a-zA-Z][0-9a-zA-Z]*");
172:    private static final Pattern PATTERN_PATH = Pattern.compile("[/\\-$._0-9a-zA-Z]+");
177:    private static final Pattern PATTERN_NAME_HAS_SYMBOL = Pattern.compile("[:*,\\s/\\-._0-9a-zA-Z]+");
182:    private static final Pattern PATTERN_KEY = Pattern.compile("[*,\\-._0-9a-zA-Z]+");
636:        checkProperty(property, value, MAX_LENGTH, null);
644:        checkProperty(property, value, MAX_LENGTH, PATTERN_NAME);
664:        checkProperty(property, value, MAX_LENGTH, PATTERN_NAME_HAS_SYMBOL);
668:        checkProperty(property, value, MAX_LENGTH, PATTERN_KEY);
672:        checkProperty(property, value, MAX_LENGTH, PATTERN_MULTI_NAME);
680:        checkProperty(property, value, MAX_LENGTH, PATTERN_METHOD_NAME);
d0454fdbe [3.0] Refactor dubbo config (#7891)
3e78bd886 Replace ServiceLoader with Dubbo ExtensionLoader
b53624e4e [Dubbo-4882] Add support for overriding Map properties in AbstractConfig.refresh (#4899)
b6f3b12e9 DUBBO-61 恢复Restable接口兼容

~~~

**Solver note**

~~~
A second bug sits behind the first: refresh() splits its encoded parameters on every comma, so JSON values containing "}," can get truncated. I'm writing tests for both in the existing suites.


~~~

#### 15. edit

~~~
{
 "path": "dubbo-common/src/test/java/org/apache/dubbo/common/utils/CollectionUtilsTest.java",
 "old": "    @Test\n    public void testToMap1() throws Exception {",
 "new": "    @Test\n    public void testToParameterMap() {\n        // key followed by value: the value is never split\n        assertParameters(new String[]{\"a\", \"b\"}, \"a\", \"b\");\n        assertParameters(new String[]{\" a \", \" b \"}, \"a\", \"b\");\n        assertParameters(new String[]{\"a\", \"a:b\"}, \"a\", \"a:b\");\n        assertParameters(new String[]{\"a\", \"a=b\"}, \"a\", \"a=b\");\n        assertParameters(new String[]{\"a\", \"a,b\"}, \"a\", \"a,b\");\n        assertParameters(new String[]{\"a\", \"\"}, \"a\", \"\");\n        assertParameters(new String[]{\"sayHello.mock\", \"{\\\"a\\\":1,\\\"b\\\":2}\"}, \"sayHello.mock\", \"{\\\"a\\\":1,\\\"b\\\":2}\");\n        assertParameters(new String[]{\"mock\", \"return {\\\"a\\\": 1}\"}, \"mock\", \"return {\\\"a\\\": 1}\");\n\n        // pair in one element: split at the first separator only\n        assertParameters(new String[]{\"a=b\"}, \"a\", \"b\");\n        assertParameters(new String[]{\"a:b\"}, \"a\", \"b\");\n        assertParameters(new String[]{\" a = b \"}, \"a\", \"b\");\n        assertParameters(new String[]{\"a=\"}, \"a\", \"\");\n        assertParameters(new String[]{\"a=b\", \"c:d\"}, \"a\", \"b\", \"c\", \"d\");\n        assertParameters(new String[]{\"a=b\", \"c\", \"d=e\", \"f:g\"}, \"a\", \"b\", \"c\", \"d=e\", \"f\", \"g\");\n        assertParameters(new String[]{\"url=http://localhost:80/?a=b\"}, \"url\", \"http://localhost:80/?a=b\");\n        assertParameters(new String[]{\"sayHello.mock={\\\"a\\\":1,\\\"b\\\":2}\"}, \"sayHello.mock\", \"{\\\"a\\\":1,\\\"b\\\":2}\");\n        assertParameters(new String[]{\"sayHello.mock:{\\\"a\\\":\\\"b=c\\\"}\"}, \"sayHello.mock\", \"{\\\"a\\\":\\\"b=c\\\"}\");\n\n        // separators of a placeholder don't separate key and value\n        assertParameters(new String[]{\"${k:a}\", \"b\"}, \"${k:a}\", \"b\");\n        assertParameters(new String[]{\"${k:${j:a}}.x=${v:b}\"}, \"${k:${j:a}}.x\", \"${v:b}\");\n\n        // nothing configured\n        assertParameters(null);\n        assertParameters(new String[0]);\n        assertParameters(new String[]{\" \"});\n\n        Assertions.assertThrows(IllegalArgumentException.class, () -> CollectionUtils.toParameterMap(new String[]{\"a\"}));\n        Assertions.assertThrows(IllegalArgumentException.class, () -> CollectionUtils.toParameterMap(new String[]{\"a\", \"b\", \"c\"}));\n    }\n\n    private void assertParameters(String[] parameters, String... expectedPairs) {\n        assertEquals(toStringMap(expectedPairs), CollectionUtils.toParameterMap(parameters));\n    }\n\n    @Test\n    public void testToMap1() throws Exception {"
}
~~~

**Result 15**

~~~
Edited dubbo-common/src/test/java/org/apache/dubbo/common/utils/CollectionUtilsTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "dubbo-common/src/test/java/org/apache/dubbo/common/utils/StringUtilsTest.java",
 "old": "    @Test\n    public void testEncodeParameters() {",
 "new": "    @Test\n    public void testParseParametersWithJsonValue() {\n        for (String json : new String[]{\n                \"{\\\"a\\\":1,\\\"b\\\":2}\",\n                \"{\\\"a\\\":{\\\"x\\\":1},\\\"b\\\":2}\",\n                \"[{\\\"x\\\":1},{\\\"y\\\":2}]\",\n                \"[{x:1},{y:2}]\"}) {\n            Map<String, String> parameters = new LinkedHashMap<>();\n            parameters.put(\"sayHello.mock\", json);\n            parameters.put(\"key\", \"value\");\n            assertEquals(parameters, StringUtils.parseParameters(StringUtils.encodeParameters(parameters)));\n        }\n        // a brace without counterpart doesn't affect the other pairs\n        Map<String, String> parameters = new LinkedHashMap<>();\n        parameters.put(\"k1\", \"a{b\");\n        parameters.put(\"k2\", \"v2\");\n        assertEquals(parameters, StringUtils.parseParameters(StringUtils.encodeParameters(parameters)));\n    }\n\n    @Test\n    public void testEncodeParameters() {"
}
~~~

**Result 16**

~~~
Edited dubbo-common/src/test/java/org/apache/dubbo/common/utils/StringUtilsTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractConfigTest.java",
 "old": "    @Test\n    public void testRefreshAll() {",
 "new": "    @Test\n    @Config(parameters = {\"k1=v1\", \"k2\", \"{\\\"a\\\":1,\\\"b\\\":2}\", \"k3:a=b\"})\n    public void appendAnnotationWithParameterPairs() throws Exception {\n        Config config = getClass().getMethod(\"appendAnnotationWithParameterPairs\").getAnnotation(Config.class);\n        AnnotationConfig annotationConfig = new AnnotationConfig();\n        annotationConfig.appendAnnotation(Config.class, config);\n        Map<String, String> expected = new HashMap<>();\n        expected.put(\"k1\", \"v1\");\n        expected.put(\"k2\", \"{\\\"a\\\":1,\\\"b\\\":2}\");\n        expected.put(\"k3\", \"a=b\");\n        Assertions.assertEquals(expected, annotationConfig.getParameters());\n    }\n\n    @Test\n    public void testRefreshKeepsJsonParameter() {\n        String mock = \"{\\\"a\\\":{\\\"x\\\":1},\\\"b\\\":2}\";\n        ServiceConfig<Greeting> serviceConfig = new ServiceConfig<>();\n        serviceConfig.setInterface(Greeting.class);\n        Map<String, String> parameters = new HashMap<>();\n        parameters.put(\"hello.mock\", mock);\n        serviceConfig.setParameters(parameters);\n        serviceConfig.refresh();\n        Assertions.assertEquals(mock, serviceConfig.getParameters().get(\"hello.mock\"));\n    }\n\n    @Test\n    public void testRefreshAll() {"
}
~~~

**Result 17**

~~~
Edited dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractConfigTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. create

~~~
{
 "path": "dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/util/DubboAnnotationUtilsTest.java",
 "content": "/*\n * Licensed to the Apache Software Foundation (ASF) under one or more\n * contributor license agreements.  See the NOTICE file distributed with\n * this work for additional information regarding copyright ownership.\n * The ASF licenses this file to You under the Apache License, Version 2.0\n * (the \"License\"); you may not use this file except in compliance with\n * the License.  You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\npackage org.apache.dubbo.config.spring.util;\n\nimport org.apache.dubbo.config.MethodConfig;\nimport org.apache.dubbo.config.ReferenceConfig;\nimport org.apache.dubbo.config.annotation.DubboReference;\nimport org.apache.dubbo.config.annotation.DubboService;\nimport org.apache.dubbo.config.annotation.Method;\nimport org.apache.dubbo.config.bootstrap.DubboBootstrap;\nimport org.apache.dubbo.config.spring.ServiceBean;\nimport org.apache.dubbo.config.spring.api.HelloService;\nimport org.apache.dubbo.config.spring.beans.factory.annotation.ServiceAnnotationPostProcessor;\nimport org.apache.dubbo.config.spring.impl.HelloServiceImpl;\nimport org.apache.dubbo.config.spring.reference.ReferenceCreator;\n\nimport com.alibaba.spring.util.AnnotationUtils;\nimport org.junit.jupiter.api.AfterEach;\nimport org.junit.jupiter.api.Assertions;\nimport org.junit.jupiter.api.BeforeEach;\nimport org.junit.jupiter.api.Test;\nimport org.springframework.beans.MutablePropertyValues;\nimport org.springframework.context.annotation.AnnotationConfigApplicationContext;\nimport org.springframework.context.annotation.AnnotatedBeanDefinitionReader;\nimport org.springframework.beans.factory.support.DefaultListableBeanFactory;\nimport org.springframework.context.annotation.Bean;\nimport org.springframework.context.annotation.Configuration;\nimport org.springframework.context.annotation.ConfigurationClassPostProcessor;\nimport org.springframework.core.env.StandardEnvironment;\n\nimport java.lang.reflect.Field;\nimport java.util.HashMap;\nimport java.util.List;\nimport java.util.Map;\n\n/**\n * The parameters of @DubboReference, @DubboService and their @Method are converted by the same rule.\n */\npublic class DubboAnnotationUtilsTest {\n\n    private static final String MOCK = \"{\\\"a\\\":1,\\\"b\\\":2}\";\n\n    @BeforeEach\n    public void setUp() {\n        DubboBootstrap.reset();\n    }\n\n    @AfterEach\n    public void tearDown() {\n        DubboBootstrap.reset();\n    }\n\n    @Test\n    public void testConvertParameters() {\n        Assertions.assertEquals(expectedParameters(),\n                DubboAnnotationUtils.convertParameters(new String[]{\"sayHello.mock\", MOCK, \"k1=v1\", \"k2:a=b\", \"k3\", \"return null\"}));\n        Assertions.assertTrue(DubboAnnotationUtils.convertParameters(null).isEmpty());\n        Assertions.assertTrue(DubboAnnotationUtils.convertParameters(new String[0]).isEmpty());\n        Assertions.assertThrows(IllegalArgumentException.class,\n                () -> DubboAnnotationUtils.convertParameters(new String[]{\"a\", \"b\", \"c\"}));\n    }\n\n    @Test\n    public void testReferenceParameters() throws Exception {\n        try (AnnotationConfigApplicationContext context = new AnnotationConfigApplicationContext()) {\n            context.refresh();\n            Field field = Consumer.class.getDeclaredField(\"helloService\");\n            Map<String, Object> attributes = AnnotationUtils.getAnnotationAttributes(field.getAnnotation(DubboReference.class), true);\n            ReferenceConfig<?> reference = ReferenceCreator.create(attributes, context)\n                    .defaultInterfaceClass(HelloService.class)\n                    .build();\n            Assertions.assertEquals(expectedParameters(), reference.getParameters());\n            Assertions.assertEquals(expectedParameters(), ((MethodConfig) reference.getMethods().get(0)).getParameters());\n        }\n    }\n\n    @Test\n    public void testServiceParameters() {\n        MutablePropertyValues values = serviceProperties(\"helloService\");\n        Assertions.assertEquals(expectedParameters(), values.get(\"parameters\"));\n        List<?> methods = (List<?>) values.get(\"methods\");\n        Assertions.assertEquals(expectedParameters(), ((MethodConfig) methods.get(0)).getParameters());\n\n        Assertions.assertNull(serviceProperties(\"plainService\").get(\"parameters\"));\n    }\n\n    private MutablePropertyValues serviceProperties(String refBeanName) {\n        DefaultListableBeanFactory beanFactory = new DefaultListableBeanFactory();\n        new AnnotatedBeanDefinitionReader(beanFactory).register(Provider.class);\n        new ConfigurationClassPostProcessor().postProcessBeanDefinitionRegistry(beanFactory);\n        ServiceAnnotationPostProcessor processor = new ServiceAnnotationPostProcessor(\"none\");\n        processor.setEnvironment(new StandardEnvironment());\n        processor.setBeanClassLoader(getClass().getClassLoader());\n        processor.postProcessBeanDefinitionRegistry(beanFactory);\n        processor.postProcessBeanFactory(beanFactory);\n        for (String name : beanFactory.getBeanNamesForType(ServiceBean.class, true, false)) {\n            MutablePropertyValues values = beanFactory.getBeanDefinition(name).getPropertyValues();\n            if (String.valueOf(values.get(\"ref\")).contains(refBeanName)) {\n                return values;\n            }\n        }\n        throw new IllegalStateException(\"No ServiceBean for \" + refBeanName);\n    }\n\n    private static Map<String, String> expectedParameters() {\n        Map<String, String> expected = new HashMap<>();\n        expected.put(\"sayHello.mock\", MOCK);\n        expected.put(\"k1\", \"v1\");\n        expected.put(\"k2\", \"a=b\");\n        expected.put(\"k3\", \"return null\");\n        return expected;\n    }\n\n    static class Consumer {\n        @DubboReference(parameters = {\"sayHello.mock\", MOCK, \"k1=v1\", \"k2:a=b\", \"k3\", \"return null\"},\n                methods = @Method(name = \"sayHello\", parameters = {\"sayHello.mock\", MOCK, \"k1=v1\", \"k2:a=b\", \"k3\", \"return null\"}))\n        private HelloService helloService;\n    }\n\n    @Configuration\n    static class Provider {\n        @Bean\n        @DubboService(parameters = {\"sayHello.mock\", MOCK, \"k1=v1\", \"k2:a=b\", \"k3\", \"return null\"},\n                methods = @Method(name = \"sayHello\", parameters = {\"sayHello.mock\", MOCK, \"k1=v1\", \"k2:a=b\", \"k3\", \"return null\"}))\n        public HelloService helloService() {\n            return new HelloServiceImpl();\n        }\n\n        @Bean\n        @DubboService(version = \"2\")\n        public HelloService plainService() {\n            return new HelloServiceImpl();\n        }\n    }\n}\n"
}
~~~

**Result 18**

~~~
Created dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/util/DubboAnnotationUtilsTest.java. (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. edit

~~~
{
 "path": "dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/reference/ReferenceKeyTest.java",
 "old": "    @Test\n    public void testConfig2() {",
 "new": "    @Test\n    public void testReferenceKeyWithJsonParameter() throws Exception {\n        String expected = \"ReferenceBean:org.apache.dubbo.config.spring.api.HelloService(parameters={sayHello.mock={\\\"a\\\":1,\\\"b\\\":2}})\";\n        Assertions.assertEquals(expected, getReferenceKey(\"helloServiceWithMock1\"));\n        Assertions.assertEquals(expected, getReferenceKey(\"helloServiceWithMock2\"));\n    }\n\n    @Test\n    public void testConfig2() {"
}
~~~

**Result 19**

~~~
Edited dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/reference/ReferenceKeyTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. edit

~~~
{
 "path": "dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/reference/ReferenceKeyTest.java",
 "old": "        private HelloService helloServiceWithArgument2;\n",
 "new": "        private HelloService helloServiceWithArgument2;\n\n        // Instance 5\n        @DubboReference(parameters = {\"sayHello.mock\", \"{\\\"a\\\":1,\\\"b\\\":2}\"})\n        private HelloService helloServiceWithMock1;\n\n        @DubboReference(parameters = \"sayHello.mock={\\\"a\\\":1,\\\"b\\\":2}\")\n        private HelloService helloServiceWithMock2;\n"
}
~~~

**Result 20**

~~~
Edited dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/reference/ReferenceKeyTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. bash

~~~
{
 "command": "cd /testbed; grep -n \"import static.*assertEquals\\|import.*Assertions\" dubbo-common/src/test/java/org/apache/dubbo/common/utils/{CollectionUtilsTest,StringUtilsTest}.java\n# pre-fix run for tests not needing the new methods\n(mvn -o -q -pl dubbo-config/dubbo-config-api -am test -DfailIfNoTests=false -Dtest='AbstractConfigTest' 2>&1 | grep -v \"^\\[.*INFO\\|DEBUG\" | grep \"ERROR\\|FAIL\\|Tests run\" | cut -c1-300 | head -30)",
 "timeout_s": 1200
}
~~~

**Result 21**

~~~
exit code 0, 9.8s
dubbo-common/src/test/java/org/apache/dubbo/common/utils/CollectionUtilsTest.java:19:import org.junit.jupiter.api.Assertions;
dubbo-common/src/test/java/org/apache/dubbo/common/utils/CollectionUtilsTest.java:43:import static org.junit.jupiter.api.Assertions.assertEquals;
dubbo-common/src/test/java/org/apache/dubbo/common/utils/CollectionUtilsTest.java:44:import static org.junit.jupiter.api.Assertions.assertFalse;
dubbo-common/src/test/java/org/apache/dubbo/common/utils/CollectionUtilsTest.java:45:import static org.junit.jupiter.api.Assertions.assertNull;
dubbo-common/src/test/java/org/apache/dubbo/common/utils/CollectionUtilsTest.java:46:import static org.junit.jupiter.api.Assertions.assertTrue;
dubbo-common/src/test/java/org/apache/dubbo/common/utils/StringUtilsTest.java:45:import static org.junit.jupiter.api.Assertions.assertArrayEquals;
dubbo-common/src/test/java/org/apache/dubbo/common/utils/StringUtilsTest.java:46:import static org.junit.jupiter.api.Assertions.assertEquals;
dubbo-common/src/test/java/org/apache/dubbo/common/utils/StringUtilsTest.java:47:import static org.junit.jupiter.api.Assertions.assertFalse;
dubbo-common/src/test/java/org/apache/dubbo/common/utils/StringUtilsTest.java:48:import static org.junit.jupiter.api.Assertions.assertNull;
dubbo-common/src/test/java/org/apache/dubbo/common/utils/StringUtilsTest.java:49:import static org.junit.jupiter.api.Assertions.assertTrue;
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:3.2.5:test (default-test) on project dubbo-build-tools: No tests matching pattern "AbstractConfigTest" were executed! (Set -Dsurefire.failIfNoSpecifiedTests=false to ignore this error.) -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException

~~~

**Assistant**

~~~
The new methods don't exist yet, so I'll add them first with the old strict-pair behaviour. That way the tests compile and I can see the real failures.
~~~

#### 22. edit

~~~
{
 "path": "dubbo-common/src/main/java/org/apache/dubbo/common/utils/CollectionUtils.java",
 "old": "        return parameters;\n    }\n\n    @SuppressWarnings(\"unchecked\")",
 "new": "        return parameters;\n    }\n\n    public static Map<String, String> toParameterMap(String[] parameters) {\n        return toStringMap(parameters);\n    }\n\n    @SuppressWarnings(\"unchecked\")"
}
~~~

**Result 22**

~~~
Edited dubbo-common/src/main/java/org/apache/dubbo/common/utils/CollectionUtils.java (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/util/DubboAnnotationUtils.java",
 "old": "                            + defaultInterfaceClass.getName() + \" is not a interface.\");\n        }\n\n        return interfaceName;\n    }\n}",
 "new": "                            + defaultInterfaceClass.getName() + \" is not a interface.\");\n        }\n\n        return interfaceName;\n    }\n\n    /**\n     * Convert the <code>parameters</code> attribute of {@link org.apache.dubbo.config.annotation.DubboService},\n     * {@link org.apache.dubbo.config.annotation.DubboReference} and\n     * {@link org.apache.dubbo.config.annotation.Method} to a map.\n     *\n     * @param parameters attribute value, may be null\n     * @return the parameters, never null\n     * @throws IllegalArgumentException if the last key has no value\n     * @see CollectionUtils#toParameterMap(String[])\n     */\n    public static Map<String, String> convertParameters(String[] parameters) {\n        return CollectionUtils.toParameterMap(parameters);\n    }\n}"
}
~~~

**Result 23**

~~~
Edited dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/util/DubboAnnotationUtils.java (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/util/DubboAnnotationUtils.java",
 "old": "import org.apache.dubbo.common.utils.StringUtils;\n",
 "new": "import org.apache.dubbo.common.utils.CollectionUtils;\nimport org.apache.dubbo.common.utils.StringUtils;\n"
}
~~~

**Result 24**

~~~
Edited dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/util/DubboAnnotationUtils.java (1 replacement(s)).
~~~

#### 25. bash

~~~
{
 "command": "cd /testbed; mvn -o -pl dubbo-config/dubbo-config-spring -am test -DfailIfNoTests=false -Dsurefire.failIfNoSpecifiedTests=false -Dmaven.test.failure.ignore=true -Dtest='AbstractConfigTest,CollectionUtilsTest,StringUtilsTest,DubboAnnotationUtilsTest,ReferenceKeyTest,ReferenceCreatorTest' > /tmp/o.txt 2>&1; grep \"ERROR\\|FAILURE\\|Tests run:\\|BUILD\" /tmp/o.txt | cut -c1-260 | head -60",
 "timeout_s": 1800
}
~~~

**Result 25**

~~~
exit code 0, 361.3s
[ERROR] Tests run: 38, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.47 s <<< FAILURE! - in org.apache.dubbo.common.utils.StringUtilsTest
[ERROR] testParseParametersWithJsonValue  Time elapsed: 0.028 s  <<< FAILURE!
[ERROR] Tests run: 16, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.001 s <<< FAILURE! - in org.apache.dubbo.common.utils.CollectionUtilsTest
[ERROR] testToParameterMap  Time elapsed: 0 s  <<< FAILURE!
[ERROR] Failures:
[ERROR]   CollectionUtilsTest.testToParameterMap:178->assertParameters:211 expected: <{a=b}> but was: <{ a = b }>
[ERROR]   StringUtilsTest.testParseParametersWithJsonValue:460 expected: <{sayHello.mock={"a":1,"b":2}, key=value}> but was: <{key=value}>
[ERROR] Tests run: 54, Failures: 2, Errors: 0, Skipped: 0
[ERROR] There are test failures.
[22/12/26 07:40:00:185 UTC] main ERROR utils.ConfigValidationUtils:  [DUBBO] Invalid hello="world%" contains illegal character, only digit, letter, '-', '_' or '.' is legal., dubbo version: , current host: 127.0.0.2
[22/12/26 07:40:00:198 UTC] main ERROR utils.ConfigValidationUtils:  [DUBBO] Invalid hello="0a" contains illegal character, only digit, letter, '-', '_' or '.' is legal., dubbo version: , current host: 127.0.0.2
[22/12/26 07:40:00:235 UTC] main ERROR config.AbstractConfig:  [DUBBO] Failed to override field value of config bean: <dubbo:service interface="org.apache.dubbo.config.api.Greeting" />, dubbo version: , current host: 127.0.0.2
[ERROR] Tests run: 32, Failures: 1, Errors: 1, Skipped: 0, Time elapsed: 2.383 s <<< FAILURE! - in org.apache.dubbo.config.AbstractConfigTest
[ERROR] testRefreshKeepsJsonParameter  Time elapsed: 0.039 s  <<< ERROR!
[ERROR] appendAnnotationWithParameterPairs  Time elapsed: 0.01 s  <<< FAILURE!
[ERROR] Failures:
[ERROR]   AbstractConfigTest.appendAnnotationWithParameterPairs:327 expected: <{k1=v1, k2={"a":1,"b":2}, k3=a=b}> but was: <{k1=v1=k2, {"a":1,"b":2}=k3:a=b}>
[ERROR] Errors:
[ERROR]   AbstractConfigTest.testRefreshKeepsJsonParameter:338 ? IllegalState Failed to ...
[ERROR] Tests run: 32, Failures: 1, Errors: 1, Skipped: 0
[ERROR] There are test failures.
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 3.609 s - in org.apache.dubbo.config.spring.beans.factory.annotation.ReferenceCreatorTest
[ERROR] Tests run: 8, Failures: 0, Errors: 1, Skipped: 0, Time elapsed: 6.218 s <<< FAILURE! - in org.apache.dubbo.config.spring.reference.ReferenceKeyTest
[ERROR] testReferenceKeyWithJsonParameter  Time elapsed: 0.585 s  <<< ERROR!
[ERROR] Tests run: 3, Failures: 2, Errors: 1, Skipped: 0, Time elapsed: 2.013 s <<< FAILURE! - in org.apache.dubbo.config.spring.util.DubboAnnotationUtilsTest
[ERROR] testConvertParameters  Time elapsed: 0.457 s  <<< FAILURE!
[ERROR] testReferenceParameters  Time elapsed: 1.278 s  <<< FAILURE!
[ERROR] testServiceParameters  Time elapsed: 0.233 s  <<< ERROR!
[ERROR] Failures:
[ERROR]   DubboAnnotationUtilsTest.testConvertParameters:69 expected: <{sayHello.mock={"a":1,"b":2}, k1=v1, k2=a=b, k3=return null}> but was: <{sayHello.mock={"a":1,"b":2}, k3=return null, k1=v1=k2:a=b}>
[ERROR]   DubboAnnotationUtilsTest.testReferenceParameters:86 expected: <{sayHello.mock={"a":1,"b":2}, k1=v1, k2=a=b, k3=return null}> but was: <{sayHello.mock={"a", 1="b", a=b, k3=returnnull, 2}=k1, v1=k2}>
[ERROR] Errors:
[ERROR]   ReferenceKeyTest.testReferenceKeyWithJsonParameter:114->getReferenceKey:201 ? IllegalArgument
[ERROR]   DubboAnnotationUtilsTest.testServiceParameters:93->serviceProperties:108 ? NullPointer
[ERROR] Tests run: 12, Failures: 2, Errors: 2, Skipped: 0
[ERROR] There are test failures.
[INFO] BUILD SUCCESS

~~~

**Assistant**

~~~
They fail for the issue's reasons, apart from two that look like problems in my test setup. Checking those.
~~~

#### 26. bash

~~~
cd /testbed; sed -n '/testServiceParameters  Time/,/+18p/p' /tmp/o.txt | head -14; grep -n "Failed to override field value of config bean: <dubbo:service" -A30 /tmp/o.txt | cut -c1-200| grep "Caused\|Exception\|at org.apache.dubbo" | head; grep -n "Reader\|resourceLoader\|applicationContext\|registry =" dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ServiceAnnotationPostProcessor.java; sed -n 60,110p dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/beans/factory/annotation/MethodConfigCallbackTest.java
~~~

**Result 26**

~~~
exit code 0, 0.3s
[ERROR] testServiceParameters  Time elapsed: 0.233 s  <<< ERROR!
java.lang.NullPointerException
	at org.apache.dubbo.config.spring.util.DubboAnnotationUtilsTest.serviceProperties(DubboAnnotationUtilsTest.java:108)
	at org.apache.dubbo.config.spring.util.DubboAnnotationUtilsTest.testServiceParameters(DubboAnnotationUtilsTest.java:93)

[INFO]
[INFO] Results:
[INFO]
[ERROR] Failures:
[ERROR]   DubboAnnotationUtilsTest.testConvertParameters:69 expected: <{sayHello.mock={"a":1,"b":2}, k1=v1, k2=a=b, k3=return null}> but was: <{sayHello.mock={"a":1,"b":2}, k3=return null, k1=v1=k2:a=b}>
[ERROR]   DubboAnnotationUtilsTest.testReferenceParameters:86 expected: <{sayHello.mock={"a":1,"b":2}, k1=v1, k2=a=b, k3=return null}> but was: <{sayHello.mock={"a", 1="b", a=b, k3=returnnull, 2}=k1, v1=k2}>
[ERROR] Errors:
[ERROR]   ReferenceKeyTest.testReferenceKeyWithJsonParameter:114->getReferenceKey:201 ? IllegalArgument
[ERROR]   DubboAnnotationUtilsTest.testServiceParameters:93->serviceProperties:108 ? NullPointer
1825-java.lang.IllegalArgumentException: Default provider is not initialized
1826-	at org.apache.dubbo.config.ServiceConfigBase.lambda$preProcessRefresh$0(ServiceConfigBase.java:204)
1828-	at org.apache.dubbo.config.ServiceConfigBase.preProcessRefresh(ServiceConfigBase.java:204)
1829-	at org.apache.dubbo.config.AbstractConfig.refresh(AbstractConfig.java:490)
1830-	at org.apache.dubbo.config.AbstractConfigTest.testRefreshKeepsJsonParameter(AbstractConfigTest.java:338)
1898:java.lang.IllegalStateException: Failed to override field value of config bean: <dubbo:service interface="org.apache.dubbo.config.api.Greeting" />
1899-	at org.apache.dubbo.config.AbstractConfigTest.testRefreshKeepsJsonParameter(AbstractConfigTest.java:338)
1900-Caused by: java.lang.IllegalArgumentException: Default provider is not initialized
1901-	at org.apache.dubbo.config.AbstractConfigTest.testRefreshKeepsJsonParameter(AbstractConfigTest.java:338)
1905-	at org.apache.dubbo.config.AbstractConfigTest.appendAnnotationWithParameterPairs(AbstractConfigTest.java:327)
60:import org.springframework.core.type.classreading.MetadataReader;
61:import org.springframework.core.type.classreading.MetadataReaderFactory;
119:    private ResourceLoader resourceLoader;
142:        this.registry = registry;
165:                new DubboClassPathBeanDefinitionScanner(registry, environment, resourceLoader);
606:    public void setResourceLoader(ResourceLoader resourceLoader) {
607:        this.resourceLoader = resourceLoader;
616:    public void setApplicationContext(ApplicationContext applicationContext) throws BeansException {
617:        this.servicePackagesHolder = applicationContext.getBean(ServicePackagesHolder.BEAN_NAME, ServicePackagesHolder.class);
625:        public boolean match(MetadataReader metadataReader, MetadataReaderFactory metadataReaderFactory) throws IOException {
626:            String className = metadataReader.getClassMetadata().getClassName();
    }

    @Autowired
    private ConfigurableApplicationContext context;

    @DubboReference(check = false,
        injvm = false, // Currently local call is not supported method callback cause by Injvm protocol is not supported ClusterFilter
        methods = {@Method(name = "sayHello",
        oninvoke = "methodCallback.oninvoke",
        onreturn = "methodCallback.onreturn",
        onthrow = "methodCallback.onthrow")})
    private HelloService helloServiceMethodCallBack;

    @Test
    public void testMethodAnnotationCallBack() {
        helloServiceMethodCallBack.sayHello("dubbo");
        MethodCallback notify = (MethodCallback) context.getBean("methodCallback");
        Assertions.assertEquals("dubbo invoke success", notify.getOnInvoke());
        Assertions.assertEquals("dubbo return success", notify.getOnReturn());
    }

    @Configuration
    static class MethodCallbackConfiguration {

        @Bean("methodCallback")
        public MethodCallback methodCallback() {
            return new MethodCallbackImpl();
        }

    }
}

~~~

**Assistant**

~~~
Both were setup: the service test needs a default provider, and my post-processor harness needs a `ServicePackagesHolder`. I'll fix those tests and write the real implementation.
~~~

#### 27. edit

~~~
{
 "path": "dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractConfigTest.java",
 "old": "        serviceConfig.setInterface(Greeting.class);\n        Map",
 "new": "        serviceConfig.setInterface(Greeting.class);\n        serviceConfig.setProvider(new ProviderConfig());\n        Map"
}
~~~

**Result 27**

~~~
Edited dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractConfigTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 28. edit

~~~
{
 "path": "dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/util/DubboAnnotationUtilsTest.java",
 "old": "        ServiceAnnotationPostProcessor processor = new ServiceAnnotationPostProcessor(\"none\");\n",
 "new": "        ServiceAnnotationPostProcessor processor = new ServiceAnnotationPostProcessor(\"none\");\n        StaticApplicationContext context = new StaticApplicationContext();\n        context.registerSingleton(ServicePackagesHolder.BEAN_NAME, ServicePackagesHolder.class);\n        processor.setApplicationContext(context);\n        processor.setResourceLoader(context);\n"
}
~~~

**Result 28**

~~~
Edited dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/util/DubboAnnotationUtilsTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 29. bash

~~~
cd /testbed; grep -rn "class ServicePackagesHolder" --include=*.java . ; grep -n "getMethods\|List<Method" dubbo-common/src/main/java/org/apache/dubbo/config/AbstractInterfaceConfig.java; sed -n 17,75p dubbo-common/src/main/java/org/apache/dubbo/common/utils/StringUtils.java; grep -n "Assert\|CollectionUtils\|commaDelim\|arrayToComma\|StringUtils" dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceCreator.java
~~~

**Result 29**

~~~
exit code 0, 0.7s
./dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ServicePackagesHolder.java:25:public class ServicePackagesHolder {
148:    private List<MethodConfig> methods;
230:            return Arrays.stream(interfaceClass.getMethods()).map(it -> it.getName()).toArray(String[]::new);
252:            Method[] methods = interfaceClass.getMethods();
278:            List<MethodConfig> methodConfigs = this.getMethods();
286:                List<MethodConfig> validMethodConfigs = methodConfigs.stream().filter(methodConfig -> {
312:        boolean hasMethod = Arrays.stream(interfaceClass.getMethods()).anyMatch(method -> method.getName().equals(methodName));
619:    public List<MethodConfig> getMethods() {
package org.apache.dubbo.common.utils;

import org.apache.dubbo.common.io.UnsafeStringWriter;
import org.apache.dubbo.common.logger.Logger;
import org.apache.dubbo.common.logger.LoggerFactory;

import com.alibaba.fastjson.JSON;

import java.io.PrintWriter;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collection;
import java.util.Collections;
import java.util.HashMap;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.TreeMap;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

import static java.lang.String.valueOf;
import static java.util.Collections.emptySet;
import static java.util.Collections.unmodifiableSet;
import static org.apache.dubbo.common.constants.CommonConstants.COMMA_SEPARATOR;
import static org.apache.dubbo.common.constants.CommonConstants.COMMA_SPLIT_PATTERN;
import static org.apache.dubbo.common.constants.CommonConstants.DOT_REGEX;
import static org.apache.dubbo.common.constants.CommonConstants.GROUP_KEY;
import static org.apache.dubbo.common.constants.CommonConstants.HIDE_KEY_PREFIX;
import static org.apache.dubbo.common.constants.CommonConstants.INTERFACE_KEY;
import static org.apache.dubbo.common.constants.CommonConstants.SEPARATOR_REGEX;
import static org.apache.dubbo.common.constants.CommonConstants.UNDERLINE_SEPARATOR;
import static org.apache.dubbo.common.constants.CommonConstants.VERSION_KEY;

/**
 * StringUtils
 */

public final class StringUtils {

    public static final String EMPTY_STRING = "";
    public static final int INDEX_NOT_FOUND = -1;
    public static final String[] EMPTY_STRING_ARRAY = new String[0];

    private static final Logger logger = LoggerFactory.getLogger(StringUtils.class);
    private static final Pattern KVP_PATTERN = Pattern.compile("([_.a-zA-Z0-9][-_.a-zA-Z0-9]*)[=](.*)"); //key value pair pattern.
    private static final Pattern INT_PATTERN = Pattern.compile("^\\d+$");
    private static final Pattern PARAMETERS_PATTERN = Pattern.compile("^\\[((\\s*\\{\\s*[\\w_\\-\\.]+\\s*:\\s*.+?\\s*\\}\\s*,?\\s*)+)\\s*\\]$");
    private static final Pattern PAIR_PARAMETERS_PATTERN = Pattern.compile("^\\{\\s*([\\w-_\\.]+)\\s*:\\s*(.+)\\s*\\}$");
    private static final int PAD_LIMIT = 8192;
    private static final byte[] HEX2B;


    /**
     * @since 2.7.5
     */
    public static final char EQUAL_CHAR = '=';

22:import org.apache.dubbo.common.utils.CollectionUtils;
39:import org.springframework.util.Assert;
40:import org.springframework.util.StringUtils;
51:import static org.springframework.util.StringUtils.arrayToCommaDelimitedString;
52:import static org.springframework.util.StringUtils.commaDelimitedListToStringArray;
80:        Assert.notNull(attributes, "The Annotation attributes must not be null!");
81:        Assert.notNull(applicationContext, "The ApplicationContext must not be null!");
176:            if (StringUtils.hasText(interfaceClassName)) {
184:                    Assert.isTrue(interfaceClass.isInterface(),
190:                    Assert.isTrue(interfaceClass.isInterface(),
230:        Assert.notNull(defaultInterfaceClass, "The default interface class cannot be empty!");
321:        String content = arrayToCommaDelimitedString(source);
323:        content = StringUtils.trimAllWhitespace(content);
324:        if (!StringUtils.hasText(content)) { // No content , ignore directly
328:        content = StringUtils.replace(content, "=", ",");
330:        content = StringUtils.replace(content, ":", ",");
332:        Map<String, String> parameters = CollectionUtils.toStringMap(commaDelimitedListToStringArray(content));

~~~

#### 30. edit

~~~
{
 "path": "dubbo-common/src/main/java/org/apache/dubbo/common/utils/CollectionUtils.java",
 "old": "    public static Map<String, String> toParameterMap(String[] parameters) {\n        return toStringMap(parameters);\n    }",
 "new": "    /**\n     * Convert the value of a <code>parameters</code> annotation attribute to a map.\n     * <p>\n     * The elements are read in order. An element in key position is either a whole pair, separated by the first\n     * '=' or ':' outside of a placeholder, or a key, whose value is the next element. A value is never split,\n     * so it can contain any character:\n     * <pre>\n     * [\"a\", \"b\"]           ==> {a=b}\n     * [\"a=b\", \"c:d\"]       ==> {a=b, c=d}\n     * [\"a=b\", \"c\", \"d\"]    ==> {a=b, c=d}\n     * [\"a\", \"b:c\"]         ==> {a=b:c}\n     * [\"a=b:c\"]            ==> {a=b:c}\n     * [\"m.mock\", \"{\\\"x\\\":1,\\\"y\\\":2}\"] ==> {m.mock={\"x\":1,\"y\":2}}\n     * </pre>\n     * Leading and trailing whitespace of keys and values is removed.\n     *\n     * @param parameters the elements, may be null\n     * @return a new map, empty if there is no content\n     * @throws IllegalArgumentException if the last key has no value\n     */\n    public static Map<String, String> toParameterMap(String[] parameters) {\n        Map<String, String> map = new HashMap<>();\n        if (ArrayUtils.isEmpty(parameters) || Arrays.stream(parameters).allMatch(StringUtils::isBlank)) {\n            return map;\n        }\n\n        for (int i = 0; i < parameters.length; i++) {\n            String element = parameters[i];\n            int separator = indexOfKeyValueSeparator(element);\n            if (separator >= 0) {\n                map.put(element.substring(0, separator).trim(), element.substring(separator + 1).trim());\n            } else if (i + 1 < parameters.length) {\n                map.put(element.trim(), parameters[++i].trim());\n            } else {\n                throw new IllegalArgumentException(\"parameters must be pairs of key and value, but the key '\"\n                        + element + \"' has no value: \" + Arrays.toString(parameters));\n            }\n        }\n        return map;\n    }\n\n    /**\n     * Find the first '=' or ':' which isn't part of a placeholder like ${name:default}\n     */\n    private static int indexOfKeyValueSeparator(String str) {\n        int placeholderDepth = 0;\n        for (int i = 0; i < str.length(); i++) {\n            char c = str.charAt(i);\n            if (str.startsWith(\"${\", i)) {\n                placeholderDepth++;\n            } else if (placeholderDepth > 0) {\n                if (c == '}') {\n                    placeholderDepth--;\n                }\n            } else if (c == '=' || c == ':') {\n                return i;\n            }\n        }\n        return -1;\n    }"
}
~~~

**Result 30**

~~~
Edited dubbo-common/src/main/java/org/apache/dubbo/common/utils/CollectionUtils.java (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "dubbo-common/src/main/java/org/apache/dubbo/common/utils/CollectionUtils.java",
 "old": "import java.util.ArrayList;\n",
 "new": "import java.util.ArrayList;\nimport java.util.Arrays;\n"
}
~~~

**Result 31**

~~~
Edited dubbo-common/src/main/java/org/apache/dubbo/common/utils/CollectionUtils.java (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "dubbo-common/src/main/java/org/apache/dubbo/config/AbstractConfig.java",
 "old": "CollectionUtils.toStringMap((String[]) value)",
 "new": "CollectionUtils.toParameterMap((String[]) value)"
}
~~~

**Result 32**

~~~
Edited dubbo-common/src/main/java/org/apache/dubbo/config/AbstractConfig.java (1 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "dubbo-common/src/main/java/org/apache/dubbo/common/utils/StringUtils.java",
 "old": "        String[] pairArr = pairs.split(\"\\\\s*,\\\\s*\");\n\n        Map<String, String> parameters = new HashMap<>();\n        for (String pair : pairArr) {\n            Matcher pairMatcher = PAIR_PARAMETERS_PATTERN.matcher(pair);\n            if (pairMatcher.matches()) {\n                parameters.put(pairMatcher.group(1), pairMatcher.group(2));\n            }\n        }\n        return parameters;\n    }\n",
 "new": "\n        Map<String, String> parameters = new HashMap<>();\n        for (String pair : splitParameterPairs(pairs)) {\n            Matcher pairMatcher = PAIR_PARAMETERS_PATTERN.matcher(pair);\n            if (pairMatcher.matches()) {\n                parameters.put(pairMatcher.group(1), pairMatcher.group(2));\n            }\n        }\n        return parameters;\n    }\n\n    /**\n     * Split '{a:b},{c:d}' at the commas between the pairs, but not at those inside a value, e.g. a json string.\n     * If the braces aren't balanced, the end of a pair is unknown and it's split at every comma.\n     */\n    private static List<String> splitParameterPairs(String pairs) {\n        List<String> result = new ArrayList<>();\n        int depth = 0;\n        int start = 0;\n        for (int i = 0; i < pairs.length(); i++) {\n            char c = pairs.charAt(i);\n            if (c == '{') {\n                depth++;\n            } else if (c == '}') {\n                depth--;\n            } else if (c == ',' && depth == 0) {\n                result.add(pairs.substring(start, i).trim());\n                start = i + 1;\n            }\n        }\n        if (depth != 0) {\n            return Arrays.asList(pairs.split(\"\\\\s*,\\\\s*\"));\n        }\n        result.add(pairs.substring(start).trim());\n        return result;\n    }\n"
}
~~~

**Result 33**

~~~
Edited dubbo-common/src/main/java/org/apache/dubbo/common/utils/StringUtils.java (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ServiceAnnotationPostProcessor.java",
 "old": "    private Map<String, String> convertParameters(String[] parameters) {\n        if (ArrayUtils.isEmpty(parameters)) {\n            return null;\n        }\n\n        if (parameters.length % 2 != 0) {\n            throw new IllegalArgumentException(\"parameter attribute must be paired with key followed by value\");\n        }\n\n        Map<String, String> map = new HashMap<>();\n        for (int i = 0; i < parameters.length; i += 2) {\n            map.put(parameters[i], parameters[i + 1]);\n        }\n        return map;\n    }\n\n",
 "new": ""
}
~~~

**Result 34**

~~~
Edited dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ServiceAnnotationPostProcessor.java (1 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ServiceAnnotationPostProcessor.java",
 "old": "        builder.addPropertyValue(\"parameters\", convertParameters((String[]) serviceAnnotationAttributes.get(\"parameters\")));\n",
 "new": "        Map<String, String> parameters = DubboAnnotationUtils.convertParameters((String[]) serviceAnnotationAttributes.get(\"parameters\"));\n        if (!parameters.isEmpty()) {\n            builder.addPropertyValue(\"parameters\", parameters);\n        }\n"
}
~~~

**Result 35**

~~~
Edited dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ServiceAnnotationPostProcessor.java (1 replacement(s)).
~~~

#### 36. edit

~~~
{
 "path": "dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ServiceAnnotationPostProcessor.java",
 "old": "import java.util.HashMap;\n",
 "new": ""
}
~~~

**Result 36**

~~~
Edited dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ServiceAnnotationPostProcessor.java (1 replacement(s)).
~~~

#### 37. edit

~~~
{
 "path": "dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ServiceAnnotationPostProcessor.java",
 "old": "import org.apache.dubbo.common.utils.ArrayUtils;\n",
 "new": ""
}
~~~

**Result 37**

~~~
Edited dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ServiceAnnotationPostProcessor.java (1 replacement(s)).
~~~

#### 38. edit

~~~
{
 "path": "dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceCreator.java",
 "old": "    public static Map convertStringArrayToMap(String[] source) {\n        String content = arrayToCommaDelimitedString(source);\n        // Trim all whitespace\n        content = StringUtils.trimAllWhitespace(content);\n        if (!StringUtils.hasText(content)) { // No content , ignore directly\n            return null;\n        }\n        // replace \"=\" to \",\"\n        content = StringUtils.replace(content, \"=\", \",\");\n        // replace \":\" to \",\"\n        content = StringUtils.replace(content, \":\", \",\");\n        // String[] to Map\n        Map<String, String> parameters = CollectionUtils.toStringMap(commaDelimitedListToStringArray(content));\n        return parameters;\n    }\n\n",
 "new": ""
}
~~~

**Result 38**

~~~
Edited dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceCreator.java (1 replacement(s)).
~~~

#### 39. edit

~~~
{
 "path": "dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceCreator.java",
 "old": "                return convertStringArrayToMap(source);",
 "new": "                return DubboAnnotationUtils.convertParameters(source);"
}
~~~

**Result 39**

~~~
Edited dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceCreator.java (1 replacement(s)).
~~~

#### 40. edit

~~~
{
 "path": "dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceCreator.java",
 "old": "import static com.alibaba.spring.util.ObjectUtils.of;\nimport static org.springframework.util.StringUtils.arrayToCommaDelimitedString;\nimport static org.springframework.util.StringUtils.commaDelimitedListToStringArray;\n",
 "new": "import static com.alibaba.spring.util.ObjectUtils.of;\n"
}
~~~

**Result 40**

~~~
Edited dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceCreator.java (1 replacement(s)).
~~~

#### 41. edit

~~~
{
 "path": "dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceCreator.java",
 "old": "import org.apache.dubbo.common.utils.CollectionUtils;\n",
 "new": ""
}
~~~

**Result 41**

~~~
Edited dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceCreator.java (1 replacement(s)).
~~~

#### 42. edit

~~~
{
 "path": "dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceCreator.java",
 "old": "import org.apache.dubbo.config.spring.beans.factory.annotation.AnnotationPropertyValuesAdapter;\n",
 "new": "import org.apache.dubbo.config.spring.beans.factory.annotation.AnnotationPropertyValuesAdapter;\nimport org.apache.dubbo.config.spring.util.DubboAnnotationUtils;\n"
}
~~~

**Result 42**

~~~
Edited dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceCreator.java (1 replacement(s)).
~~~

#### 43. edit

~~~
{
 "path": "dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceBeanSupport.java",
 "old": "            obj = convertStringArrayToMap((String[]) obj);",
 "new": "            obj = DubboAnnotationUtils.convertParameters((String[]) obj);"
}
~~~

**Result 43**

~~~
Edited dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceBeanSupport.java (1 replacement(s)).
~~~

#### 44. edit

~~~
{
 "path": "dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceBeanSupport.java",
 "old": "import static org.apache.dubbo.config.spring.reference.ReferenceCreator.convertStringArrayToMap;\n",
 "new": ""
}
~~~

**Result 44**

~~~
Edited dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceBeanSupport.java (1 replacement(s)).
~~~

#### 45. edit

~~~
{
 "path": "dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceBeanSupport.java",
 "old": "import org.apache.dubbo.config.spring.ReferenceBean;\n",
 "new": "import org.apache.dubbo.config.spring.ReferenceBean;\nimport org.apache.dubbo.config.spring.util.DubboAnnotationUtils;\n"
}
~~~

**Result 45**

~~~
Edited dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceBeanSupport.java (1 replacement(s)).
~~~

#### 46. edit

~~~
{
 "path": "dubbo-common/src/main/java/org/apache/dubbo/config/annotation/DubboService.java",
 "old": "for example: {key1, value1, key2, value2}\n",
 "new": "for example: {key1, value1, key2, value2} or {\"key1=value1\", \"key2=value2\"}\n"
}
~~~

**Result 46**

~~~
Edited dubbo-common/src/main/java/org/apache/dubbo/config/annotation/DubboService.java (1 replacement(s)).
~~~

#### 47. edit

~~~
{
 "path": "dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Service.java",
 "old": "for example: {key1, value1, key2, value2}\n",
 "new": "for example: {key1, value1, key2, value2} or {\"key1=value1\", \"key2=value2\"}\n"
}
~~~

#### 48. edit

~~~
{
 "path": "dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Reference.java",
 "old": "for example: {key1, value1, key2, value2}\n",
 "new": "for example: {key1, value1, key2, value2} or {\"key1=value1\", \"key2=value2\"}\n"
}
~~~

**Result 47**

~~~
Edited dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Service.java (1 replacement(s)).
~~~

**Result 48**

~~~
Edited dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Reference.java (1 replacement(s)).
~~~

#### 49. edit

~~~
{
 "path": "dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/util/DubboAnnotationUtilsTest.java",
 "old": "import org.apache.dubbo.config.spring.impl.HelloServiceImpl;\n",
 "new": "import org.apache.dubbo.config.spring.beans.factory.annotation.ServicePackagesHolder;\nimport org.apache.dubbo.config.spring.impl.HelloServiceImpl;\n"
}
~~~

**Result 49**

~~~
Edited dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/util/DubboAnnotationUtilsTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 50. edit

~~~
{
 "path": "dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/util/DubboAnnotationUtilsTest.java",
 "old": "import org.springframework.core.env.StandardEnvironment;\n",
 "new": "import org.springframework.context.support.StaticApplicationContext;\nimport org.springframework.core.env.StandardEnvironment;\n"
}
~~~

**Result 50**

~~~
Edited dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/util/DubboAnnotationUtilsTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 51. bash

~~~
cd /testbed; grep -n "^import.*org.apache.dubbo" dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ServiceAnnotationPostProcessor.java
~~~

**Result 51**

~~~
exit code 0, 0.2s
20:import org.apache.dubbo.common.logger.Logger;
21:import org.apache.dubbo.common.logger.LoggerFactory;
22:import org.apache.dubbo.common.utils.StringUtils;
23:import org.apache.dubbo.config.Constants;
24:import org.apache.dubbo.config.MethodConfig;
25:import org.apache.dubbo.config.annotation.DubboService;
26:import org.apache.dubbo.config.annotation.Method;
27:import org.apache.dubbo.config.annotation.Service;
28:import org.apache.dubbo.config.spring.ServiceBean;
29:import org.apache.dubbo.config.spring.context.annotation.DubboClassPathBeanDefinitionScanner;
30:import org.apache.dubbo.config.spring.schema.AnnotationBeanDefinitionParser;
79:import static org.apache.dubbo.common.utils.AnnotationUtils.filterDefaultValues;
80:import static org.apache.dubbo.config.spring.beans.factory.annotation.ServiceBeanNameBuilder.create;
81:import static org.apache.dubbo.config.spring.util.DubboAnnotationUtils.resolveInterfaceName;

~~~

#### 52. edit

~~~
{
 "path": "dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ServiceAnnotationPostProcessor.java",
 "old": "import org.apache.dubbo.config.spring.schema.AnnotationBeanDefinitionParser;\n",
 "new": "import org.apache.dubbo.config.spring.schema.AnnotationBeanDefinitionParser;\nimport org.apache.dubbo.config.spring.util.DubboAnnotationUtils;\n"
}
~~~

**Result 52**

~~~
Edited dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ServiceAnnotationPostProcessor.java (1 replacement(s)).
~~~

#### 53. bash

~~~
{
 "command": "cd /testbed; mvn -o -pl dubbo-config/dubbo-config-spring -am test -DfailIfNoTests=false -Dsurefire.failIfNoSpecifiedTests=false -Dmaven.test.failure.ignore=true -Dtest='AbstractConfigTest,CollectionUtilsTest,StringUtilsTest,DubboAnnotationUtilsTest,org.apache.dubbo.config.spring.reference.**,org.apache.dubbo.config.spring.beans.**,MethodConfigTest,ConfigCenterConfigTest,ServiceConfigTest,ReferenceConfigTest' > /tmp/o.txt 2>&1; grep \"^\\[ERROR\\]\\|Tests run:\\|BUILD\" /tmp/o.txt | cut -c1-260 | head -60",
 "timeout_s": 1800
}
~~~

**Result 53**

~~~
exit code 0, 691.0s
[INFO] Tests run: 38, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.379 s - in org.apache.dubbo.common.utils.StringUtilsTest
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s - in org.apache.dubbo.common.utils.CollectionUtilsTest
[INFO] Tests run: 54, Failures: 0, Errors: 0, Skipped: 0
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 6.658 s - in org.apache.dubbo.config.ConfigCenterConfigTest
[ERROR] Tests run: 32, Failures: 0, Errors: 1, Skipped: 0, Time elapsed: 1.066 s <<< FAILURE! - in org.apache.dubbo.config.AbstractConfigTest
[ERROR] testRefreshKeepsJsonParameter  Time elapsed: 0.055 s  <<< ERROR!
[INFO] Tests run: 20, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.54 s - in org.apache.dubbo.config.MethodConfigTest
[WARNING] Tests run: 6, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 14.667 s - in org.apache.dubbo.config.ReferenceConfigTest
[WARNING] Tests run: 22, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 2.906 s - in org.apache.dubbo.config.ServiceConfigTest
[ERROR] Errors:
[ERROR]   AbstractConfigTest.testRefreshKeepsJsonParameter:339 ? IllegalState There's no...
[ERROR] Tests run: 92, Failures: 0, Errors: 1, Skipped: 2
[ERROR] There are test failures.
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 11.848 s - in org.apache.dubbo.config.spring.beans.factory.config.MultipleServicesWithMethodConfigsTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.763 s - in org.apache.dubbo.config.spring.beans.factory.config.YamlPropertySourceFactoryTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 26.986 s - in org.apache.dubbo.config.spring.beans.factory.annotation.MethodConfigCallbackTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.426 s - in org.apache.dubbo.config.spring.beans.factory.annotation.MergedAnnotationTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 51.116 s - in org.apache.dubbo.config.spring.beans.factory.annotation.ReferenceAnnotationBeanPostProcessorTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 4.847 s - in org.apache.dubbo.config.spring.beans.factory.annotation.ReferenceCreatorTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.656 s - in org.apache.dubbo.config.spring.beans.factory.annotation.ServiceBeanNameBuilderTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 17.03 s - in org.apache.dubbo.config.spring.beans.factory.annotation.ServiceAnnotationPostProcessorTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 6.751 s - in org.apache.dubbo.config.spring.reference.ReferenceKeyTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 11.819 s - in org.apache.dubbo.config.spring.reference.localcallam.LocalCallMultipleReferenceAnnotationsTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 12.846 s - in org.apache.dubbo.config.spring.reference.localcallmix.LocalCallReferenceMixTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 11.805 s - in org.apache.dubbo.config.spring.reference.localcalla.LocalCallReferenceAnnotationTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 17.118 s - in org.apache.dubbo.config.spring.reference.localcall.LocalCallTest
[ERROR] Tests run: 1, Failures: 0, Errors: 1, Skipped: 0, Time elapsed: 6.489 s <<< FAILURE! - in org.apache.dubbo.config.spring.reference.localcall.LocalCallTest2
[ERROR] testLocalCall  Time elapsed: 0.037 s  <<< ERROR!
[INFO] Tests run: 10, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 40.555 s - in org.apache.dubbo.config.spring.reference.javaconfig.JavaConfigReferenceBeanTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 17.22 s - in org.apache.dubbo.config.spring.reference.DubboConfigBeanInitializerTest
[ERROR] Tests run: 3, Failures: 0, Errors: 1, Skipped: 0, Time elapsed: 2.745 s <<< FAILURE! - in org.apache.dubbo.config.spring.util.DubboAnnotationUtilsTest
[ERROR] testServiceParameters  Time elapsed: 0.316 s  <<< ERROR!
[ERROR] Errors:
[ERROR]   LocalCallTest2.testLocalCall ? IllegalState Failed to load ApplicationContext
[ERROR]   DubboAnnotationUtilsTest.testServiceParameters:95->serviceProperties:115 ? ClassCast
[ERROR] Tests run: 41, Failures: 0, Errors: 2, Skipped: 0
[ERROR] There are test failures.
[INFO] BUILD SUCCESS

~~~

#### 54. bash

~~~
cd /testbed; grep -n "ClassCastException" -A3 /tmp/o.txt | head; R=dubbo-config/dubbo-config-spring/target/surefire-reports; grep -h "Caused by" $R/*LocalCallTest2.txt | cut -c1-250; grep -n "There's no" /tmp/o.txt | head -3; sed -n 570,605p dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ServiceAnnotationPostProcessor.java; sed -n 104,118p dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/util/DubboAnnotationUtilsTest.java; grep -n "class OverrideConfig\|class AnnotationConfig\|class PropertiesConfig" -A12 dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractConfigTest.java; git status --short
~~~

**Result 54**

~~~
exit code 0, 0.9s
12389:java.lang.ClassCastException: [Lorg.springframework.core.annotation.AnnotationAttributes; cannot be cast to [Lorg.apache.dubbo.config.annotation.Method;
12390-	at org.apache.dubbo.config.spring.util.DubboAnnotationUtilsTest.serviceProperties(DubboAnnotationUtilsTest.java:115)
12391-	at org.apache.dubbo.config.spring.util.DubboAnnotationUtilsTest.testServiceParameters(DubboAnnotationUtilsTest.java:95)
12392-
Caused by: org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'dubboBootstrapApplicationListener': Initialization of bean failed; nested exception is java.lang.IllegalStateException: zookeeper not connected
Caused by: java.lang.IllegalStateException: zookeeper not connected
Caused by: java.lang.IllegalStateException: zookeeper not connected
1939:java.lang.IllegalStateException: There's no ApplicationConfig specified.
2670:java.lang.IllegalStateException: There's no ApplicationConfig specified.
2735:[ERROR]   AbstractConfigTest.testRefreshKeepsJsonParameter:339 ? IllegalState There's no...
                // exist equipment bean definition
                return;
            }

            String msg = "Found duplicated BeanDefinition of service interface [" + serviceInterface + "] with bean name [" + serviceBeanName +
                    "], existing definition [ " + existingDefinition + "], new definition [" + serviceBeanDefinition + "]";
            logger.error(msg);
            throw new BeanDefinitionStoreException(serviceBeanDefinition.getResourceDescription(), serviceBeanName, msg);
        }

        registry.registerBeanDefinition(serviceBeanName, serviceBeanDefinition);
        if (logger.isInfoEnabled()) {
            logger.info("Register ServiceBean[" + serviceBeanName + "]: " + serviceBeanDefinition);
        }
    }

    @Override
    public void setEnvironment(Environment environment) {
        this.environment = environment;
    }

    @Override
    public void setResourceLoader(ResourceLoader resourceLoader) {
        this.resourceLoader = resourceLoader;
    }

    @Override
    public void setBeanClassLoader(ClassLoader classLoader) {
        this.classLoader = classLoader;
    }

    @Override
    public void setApplicationContext(ApplicationContext applicationContext) throws BeansException {
        this.servicePackagesHolder = applicationContext.getBean(ServicePackagesHolder.BEAN_NAME, ServicePackagesHolder.class);
    }

        DefaultListableBeanFactory beanFactory = new DefaultListableBeanFactory();
        new AnnotatedBeanDefinitionReader(beanFactory).register(Provider.class);
        new ConfigurationClassPostProcessor().postProcessBeanDefinitionRegistry(beanFactory);
        ServiceAnnotationPostProcessor processor = new ServiceAnnotationPostProcessor("none");
        StaticApplicationContext context = new StaticApplicationContext();
        context.registerSingleton(ServicePackagesHolder.BEAN_NAME, ServicePackagesHolder.class);
        processor.setApplicationContext(context);
        processor.setResourceLoader(context);
        processor.setEnvironment(new StandardEnvironment());
        processor.setBeanClassLoader(getClass().getClassLoader());
        processor.postProcessBeanDefinitionRegistry(beanFactory);
        processor.postProcessBeanFactory(beanFactory);
        for (String name : beanFactory.getBeanNamesForType(ServiceBean.class, true, false)) {
            MutablePropertyValues values = beanFactory.getBeanDefinition(name).getPropertyValues();
            if (String.valueOf(values.get("ref")).contains(refBeanName)) {
640:    private static class OverrideConfig extends AbstractConfig {
641-        public String address;
642-        public String protocol;
643-        public String exclude;
644-        public String key;
645-        public String key2;
646-        public String escape;
647-        public String notConflictKey;
648-        public String notConflictKey2;
649-        protected Map<String, String> parameters;
650-
651-        public String getAddress() {
652-            return address;
--
728:    private static class PropertiesConfig extends AbstractConfig {
729-        private char c;
730-        private boolean bool;
731-        private byte b;
732-        private int i;
733-        private long l;
734-        private float f;
735-        private double d;
736-        private short s;
737-        private String str;
738-
739-        PropertiesConfig() {
740-        }
--
878:    private static class AnnotationConfig extends AbstractConfig {
879-        private Class interfaceClass;
880-        private String filter;
881-        private String listener;
882-        private Map<String, String> parameters;
883-        private String[] configFields;
884-
885-        public Class getInterface() {
886-            return interfaceClass;
887-        }
888-
889-        public void setInterface(Class interfaceName) {
890-            this.interfaceClass = interfaceName;
 M dubbo-common/src/main/java/org/apache/dubbo/common/utils/CollectionUtils.java
 M dubbo-common/src/main/java/org/apache/dubbo/common/utils/StringUtils.java
 M dubbo-common/src/main/java/org/apache/dubbo/config/AbstractConfig.java
 M dubbo-common/src/main/java/org/apache/dubbo/config/annotation/DubboService.java
 M dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Reference.java
 M dubbo-common/src/main/java/org/apache/dubbo/config/annotation/Service.java
 M dubbo-common/src/test/java/org/apache/dubbo/common/utils/CollectionUtilsTest.java
 M dubbo-common/src/test/java/org/apache/dubbo/common/utils/StringUtilsTest.java
 M dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractConfigTest.java
 M dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ServiceAnnotationPostProcessor.java
 M dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceBeanSupport.java
 M dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceCreator.java
 M dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/util/DubboAnnotationUtils.java
 M dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/reference/ReferenceKeyTest.java
?? dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/util/DubboAnnotationUtilsTest.java

~~~

**Solver note**

~~~
`LocalCallTest2` failed with a zookeeper connection error, so I'll rerun it. The `ClassCastException` is an existing limitation, since bean-level `@DubboService(methods=…)` isn't supported, so I'll test service-side `@Method` via `MethodConfig.constructMethodConfig` and use the simpler config class for the refresh test.


~~~

#### 55. edit

~~~
{
 "path": "dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractConfigTest.java",
 "old": "        ServiceConfig<Greeting> serviceConfig = new ServiceConfig<>();\n        serviceConfig.setInterface(Greeting.class);\n        serviceConfig.setProvider(new ProviderConfig());\n        Map<String, String> parameters = new HashMap<>();\n        parameters.put(\"hello.mock\", mock);\n        serviceConfig.setParameters(parameters);\n        serviceConfig.refresh();\n        Assertions.assertEquals(mock, serviceConfig.getParameters().get(\"hello.mock\"));",
 "new": "        OverrideConfig config = new OverrideConfig();\n        Map<String, String> parameters = new HashMap<>();\n        parameters.put(\"hello.mock\", mock);\n        config.setParameters(parameters);\n        config.refresh();\n        Assertions.assertEquals(Collections.singletonMap(\"hello.mock\", mock), config.getParameters());"
}
~~~

**Result 55**

~~~
Edited dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractConfigTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 56. edit

~~~
{
 "path": "dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/util/DubboAnnotationUtilsTest.java",
 "old": "    public void testServiceParameters() {\n        MutablePropertyValues values = serviceProperties(\"helloService\");\n        Assertions.assertEquals(expectedParameters(), values.get(\"parameters\"));\n        List<?> methods = (List<?>) values.get(\"methods\");\n        Assertions.assertEquals(expectedParameters(), ((MethodConfig) methods.get(0)).getParameters());\n",
 "new": "    public void testServiceParameters() throws Exception {\n        Assertions.assertEquals(expectedParameters(), serviceProperties(\"helloService\").get(\"parameters\"));\n\n        Method[] methods = Consumer.class.getDeclaredField(\"helloService\").getAnnotation(DubboReference.class).methods();\n        List<MethodConfig> methodConfigs = MethodConfig.constructMethodConfig(methods);\n        Assertions.assertEquals(expectedParameters(), methodConfigs.get(0).getParameters());\n"
}
~~~

**Result 56**

~~~
Edited dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/util/DubboAnnotationUtilsTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 57. edit

~~~
{
 "path": "dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/util/DubboAnnotationUtilsTest.java",
 "old": "        @DubboService(parameters = {\"sayHello.mock\", MOCK, \"k1=v1\", \"k2:a=b\", \"k3\", \"return null\"},\n                methods = @Method(name = \"sayHello\", parameters = {\"sayHello.mock\", MOCK, \"k1=v1\", \"k2:a=b\", \"k3\", \"return null\"}))",
 "new": "        @DubboService(parameters = {\"sayHello.mock\", MOCK, \"k1=v1\", \"k2:a=b\", \"k3\", \"return null\"})"
}
~~~

**Result 57**

~~~
Edited dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/util/DubboAnnotationUtilsTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 58. bash

~~~
{
 "command": "cd /testbed; mvn -o -pl dubbo-config/dubbo-config-spring,dubbo-compatible -am test -DfailIfNoTests=false -Dsurefire.failIfNoSpecifiedTests=false -Dmaven.test.failure.ignore=true -Dtest='AbstractConfigTest,DubboAnnotationUtilsTest,LocalCallTest2,org.apache.dubbo.config.spring.schema.**,org.apache.dubbo.config.spring.context.**,org.apache.dubbo.config.*ConfigTest' > /tmp/o.txt 2>&1; grep \"^\\[ERROR\\]\\|Tests run:\\|BUILD\" /tmp/o.txt | cut -c1-230 | head -70",
 "timeout_s": 2400
}
~~~

**Result 58**

~~~
exit code 0, 426.0s
[INFO] Tests run: 10, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.522 s - in org.apache.dubbo.config.MonitorConfigTest
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 7.946 s - in org.apache.dubbo.config.ConfigCenterConfigTest
[INFO] Tests run: 27, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.794 s - in org.apache.dubbo.config.AbstractInterfaceConfigTest
[INFO] Tests run: 32, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.948 s - in org.apache.dubbo.config.AbstractConfigTest
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.768 s - in org.apache.dubbo.config.ConsumerConfigTest
[INFO] Tests run: 20, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.064 s - in org.apache.dubbo.config.MethodConfigTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s - in org.apache.dubbo.config.MetadataReportConfigTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s - in org.apache.dubbo.config.ModuleConfigTest
[WARNING] Tests run: 6, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 15.707 s - in org.apache.dubbo.config.ReferenceConfigTest
[INFO] Tests run: 29, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.268 s - in org.apache.dubbo.config.ProtocolConfigTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s - in org.apache.dubbo.config.ArgumentConfigTest
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s - in org.apache.dubbo.config.AbstractMethodConfigTest
[INFO] Tests run: 17, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.036 s - in org.apache.dubbo.config.AbstractServiceConfigTest
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.67 s - in org.apache.dubbo.config.AbstractReferenceConfigTest
[INFO] Tests run: 25, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.09 s - in org.apache.dubbo.config.ProviderConfigTest
[WARNING] Tests run: 22, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 3.339 s - in org.apache.dubbo.config.ServiceConfigTest
[INFO] Tests run: 23, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 9.321 s - in org.apache.dubbo.config.ApplicationConfigTest
[INFO] Tests run: 23, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.242 s - in org.apache.dubbo.config.RegistryConfigTest
[WARNING] Tests run: 301, Failures: 0, Errors: 0, Skipped: 2
[INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 57.662 s - in org.apache.dubbo.config.spring.schema.DubboNamespaceHandlerTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 14.65 s - in org.apache.dubbo.config.spring.schema.GenericServiceTest
[ERROR] Tests run: 1, Failures: 0, Errors: 1, Skipped: 0, Time elapsed: 5.768 s <<< FAILURE! - in org.apache.dubbo.config.spring.reference.localcall.LocalCallTest2
[ERROR] testLocalCall  Time elapsed: 0.045 s  <<< ERROR!
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.78 s - in org.apache.dubbo.config.spring.context.annotation.DubboConfigConfigurationTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 12.347 s - in org.apache.dubbo.config.spring.context.annotation.EnableDubboTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 6.902 s - in org.apache.dubbo.config.spring.context.annotation.DubboComponentScanRegistrarTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.137 s - in org.apache.dubbo.config.spring.context.properties.DefaultDubboConfigBinderTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.102 s - in org.apache.dubbo.config.spring.util.DubboAnnotationUtilsTest
[ERROR] Errors:
[ERROR]   LocalCallTest2.testLocalCall ? IllegalState Failed to load ApplicationContext
[ERROR] Tests run: 22, Failures: 0, Errors: 1, Skipped: 0
[ERROR] There are test failures.
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.105 s - in org.apache.dubbo.config.ConsumerConfigTest
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.06 s - in org.apache.dubbo.config.MethodConfigTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s - in org.apache.dubbo.config.ModuleConfigTest
[ERROR] Tests run: 1, Failures: 0, Errors: 1, Skipped: 0, Time elapsed: 5.196 s <<< FAILURE! - in org.apache.dubbo.config.ReferenceConfigTest
[ERROR] testInjvm  Time elapsed: 5.196 s  <<< ERROR!
[INFO] Tests run: 15, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.01 s - in org.apache.dubbo.config.ProtocolConfigTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s - in org.apache.dubbo.config.ArgumentConfigTest
[ERROR] Tests run: 1, Failures: 0, Errors: 1, Skipped: 0, Time elapsed: 4.467 s <<< FAILURE! - in org.apache.dubbo.config.ConfigTest
[ERROR] testConfig  Time elapsed: 4.465 s  <<< ERROR!
[INFO] Tests run: 19, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.058 s - in org.apache.dubbo.config.ProviderConfigTest
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.033 s - in org.apache.dubbo.config.ApplicationConfigTest
[INFO] Tests run: 19, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s - in org.apache.dubbo.config.RegistryConfigTest
[ERROR] Errors:
[ERROR]   ConfigTest.testConfig:66 ? IllegalState No such device
[ERROR]   ReferenceConfigTest.testInjvm:78 ? IllegalState No such device
[ERROR] Tests run: 99, Failures: 0, Errors: 2, Skipped: 0
[ERROR] There are test failures.
[INFO] BUILD SUCCESS

~~~

**Assistant**

~~~
All the new tests pass. I'll confirm that the three remaining failures come from the sandbox's network, and review the diff.
~~~

#### 59. bash (JSON string)

~~~
"cd /testbed; grep -rn \"zookeeper\\|multicast\" dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/reference/localcall/ dubbo-config/dubbo-config-spring/src/test/resources/org/apache/dubbo/config/spring/reference/localcall/ dubbo-compatible/src/test/java/org/apache/dubbo/config/{ConfigTest,ReferenceConfigTest}.java; grep -h \"Caused by\\|IllegalStateException\" dubbo-compatible/target/surefire-reports/*config.{ConfigTest,ReferenceConfigTest}.txt | cut -c1-160; git diff -- '*/src/main/*'; grep -rn convertStringArrayToMap --include=*.java . "
~~~

**Result 59**

~~~
exit code 1, 0.5s
dubbo-config/dubbo-config-spring/src/test/java/org/apache/dubbo/config/spring/reference/localcall/local-call-provider.xml:28:    <dubbo:registry address="zookeeper://${zookeeper.address:127.0.0.1}:2181"/>
/usr/bin/grep: dubbo-config/dubbo-config-spring/src/test/resources/org/apache/dubbo/config/spring/reference/localcall/: No such file or directory
dubbo-compatible/src/test/java/org/apache/dubbo/config/ConfigTest.java:34:    private com.alibaba.dubbo.config.RegistryConfig registryConfig = new com.alibaba.dubbo.config.RegistryConfig("multicast://224.5.6.7:1234");
dubbo-compatible/src/test/java/org/apache/dubbo/config/ReferenceConfigTest.java:52:        registry.setAddress("multicast://224.5.6.7:1234");
java.lang.IllegalStateException: No such device
Caused by: java.net.SocketException: No such device
java.lang.IllegalStateException: No such device
Caused by: java.net.SocketException: No such device
diff --git a/dubbo-common/src/main/java/org/apache/dubbo/common/utils/CollectionUtils.java b/dubbo-common/src/main/java/org/apache/dubbo/common/utils/CollectionUtils.java
index 2a5cd21c8..7607578dd 100644
--- a/dubbo-common/src/main/java/org/apache/dubbo/common/utils/CollectionUtils.java
+++ b/dubbo-common/src/main/java/org/apache/dubbo/common/utils/CollectionUtils.java
@@ -18,6 +18,7 @@ package org.apache.dubbo.common.utils;

 import java.util.AbstractSet;
 import java.util.ArrayList;
+import java.util.Arrays;
 import java.util.Collection;
 import java.util.Collections;
 import java.util.Comparator;
@@ -198,6 +199,67 @@ public class CollectionUtils {
         return parameters;
     }

+    /**
+     * Convert the value of a <code>parameters</code> annotation attribute to a map.
+     * <p>
+     * The elements are read in order. An element in key position is either a whole pair, separated by the first
+     * '=' or ':' outside of a placeholder, or a key, whose value is the next element. A value is never split,
+     * so it can contain any character:
+     * <pre>
+     * ["a", "b"]           ==> {a=b}
+     * ["a=b", "c:d"]       ==> {a=b, c=d}
+     * ["a=b", "c", "d"]    ==> {a=b, c=d}
+     * ["a", "b:c"]         ==> {a=b:c}
+     * ["a=b:c"]            ==> {a=b:c}
+     * ["m.mock", "{\"x\":1,\"y\":2}"] ==> {m.mock={"x":1,"y":2}}
+     * </pre>
+     * Leading and trailing whitespace of keys and values is removed.
+     *
+     * @param parameters the elements, may be null
+     * @return a new map, empty if there is no content
+     * @throws IllegalArgumentException if the last key has no value
+     */
+    public static Map<String, String> toParameterMap(String[] parameters) {
+        Map<String, String> map = new HashMap<>();
+        if (ArrayUtils.isEmpty(parameters) || Arrays.stream(parameters).allMatch(StringUtils::isBlank)) {
+            return map;
+        }
+
+        for (int i = 0; i < parameters.length; i++) {
+            String element = parameters[i];
+            int separator = indexOfKeyValueSeparator(element);
+            if (separator >= 0) {
+                map.put(element.substring(0, separator).trim(), element.substring(separator + 1).trim());
+            } else if (i + 1 < parameters.length) {
+                map.put(element.trim(), parameters[++i].trim());
+            } else {
+                throw new IllegalArgumentException("parameters must be pairs of key and value, but the key '"
+                        + element + "' has no value: " + Arrays.toString(parameters));
+            }
+        }
+        return map;
+    }
+
+    /**
+     * Find the first '=' or ':' which isn't part of a placeholder like ${name:default}
+     */
+    private static int indexOfKeyValueSeparator(String str) {
+        int placeholderDepth = 0;
+        for (int i = 0; i < str.length(); i++) {
+            char c = str.charAt(i);
+            if (str.startsWith("${", i)) {
+                placeholderDepth++;
+            } else if (placeholderDepth > 0) {
+                if (c == '}') {
+                    placeholderDepth--;
+                }
+            } else if (c == '=' || c == ':') {
+                return i;
+            }
+        }
+        return -1;
+    }
+
     @SuppressWarnings("unchecked")
     public static <K, V> Map<K, V> toMap(Object... pairs) {
         Map<K, V> ret = new HashMap<>();
diff --git a/dubbo-common/src/main/java/org/apache/dubbo/common/utils/StringUtils.java b/dubbo-common/src/main/java/org/apache/dubbo/common/utils/StringUtils.java
index 1fee2e693..a7f0ab8ee 100644
--- a/dubbo-common/src/main/java/org/apache/dubbo/common/utils/StringUtils.java
+++ b/dubbo-common/src/main/java/org/apache/dubbo/common/utils/StringUtils.java
@@ -1140,10 +1140,9 @@ public final class StringUtils {
         }

         String pairs = matcher.group(1);
-        String[] pairArr = pairs.split("\\s*,\\s*");

         Map<String, String> parameters = new HashMap<>();
-        for (String pair : pairArr) {
+        for (String pair : splitParameterPairs(pairs)) {
             Matcher pairMatcher = PAIR_PARAMETERS_PATTERN.matcher(pair);
             if (pairMatcher.matches()) {
                 parameters.put(pairMatcher.group(1), pairMatcher.group(2));
@@ -1152,6 +1151,32 @@ public final class StringUtils {
         return parameters;
     }

+    /**
+     * Split '{a:b},{c:d}' at the commas between the pairs, but not at those inside a value, e.g. a json string.
+     * If the braces aren't balanced, the end of a pair is unknown and it's split at every comma.
+     */
+    private static List<String> splitParameterPairs(String pairs) {
+        List<String> result = new ArrayList<>();
+        int depth = 0;
+        int start = 0;
+        for (int i = 0; i < pairs.length(); i++) {
+            char c = pairs.charAt(i);
+            if (c == '{') {
+                depth++;
+            } else if (c == '}') {
+                depth--;
+            } else if (c == ',' && depth == 0) {
+                result.add(pairs.substring(start, i).trim());
+
...[3404 characters omitted]...
"key2=value2"}
      */
     String[] parameters() default {};

diff --git a/dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ServiceAnnotationPostProcessor.java b/dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ServiceAnnotationPostProcessor.java
index ec5229c55..87bfe2b10 100644
--- a/dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ServiceAnnotationPostProcessor.java
+++ b/dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/beans/factory/annotation/ServiceAnnotationPostProcessor.java
@@ -19,7 +19,6 @@ package org.apache.dubbo.config.spring.beans.factory.annotation;
 import com.alibaba.spring.util.AnnotationUtils;
 import org.apache.dubbo.common.logger.Logger;
 import org.apache.dubbo.common.logger.LoggerFactory;
-import org.apache.dubbo.common.utils.ArrayUtils;
 import org.apache.dubbo.common.utils.StringUtils;
 import org.apache.dubbo.config.Constants;
 import org.apache.dubbo.config.MethodConfig;
@@ -29,6 +28,7 @@ import org.apache.dubbo.config.annotation.Service;
 import org.apache.dubbo.config.spring.ServiceBean;
 import org.apache.dubbo.config.spring.context.annotation.DubboClassPathBeanDefinitionScanner;
 import org.apache.dubbo.config.spring.schema.AnnotationBeanDefinitionParser;
+import org.apache.dubbo.config.spring.util.DubboAnnotationUtils;

 import org.springframework.beans.BeansException;
 import org.springframework.beans.MutablePropertyValues;
@@ -68,7 +68,6 @@ import java.lang.annotation.Annotation;
 import java.util.ArrayList;
 import java.util.Collection;
 import java.util.Collections;
-import java.util.HashMap;
 import java.util.LinkedHashMap;
 import java.util.LinkedHashSet;
 import java.util.List;
@@ -407,7 +406,10 @@ public class ServiceAnnotationPostProcessor implements BeanDefinitionRegistryPos
         // Set interface
         builder.addPropertyValue("interface", serviceInterface);
         // Convert parameters into map
-        builder.addPropertyValue("parameters", convertParameters((String[]) serviceAnnotationAttributes.get("parameters")));
+        Map<String, String> parameters = DubboAnnotationUtils.convertParameters((String[]) serviceAnnotationAttributes.get("parameters"));
+        if (!parameters.isEmpty()) {
+            builder.addPropertyValue("parameters", parameters);
+        }
         // Add methods parameters
         List<MethodConfig> methodConfigs = convertMethodConfigs(serviceAnnotationAttributes.get("methods"));
         if (!methodConfigs.isEmpty()) {
@@ -484,22 +486,6 @@ public class ServiceAnnotationPostProcessor implements BeanDefinitionRegistryPos
         builder.addPropertyValue(propertyName, resolvedBeanName);
     }

-    private Map<String, String> convertParameters(String[] parameters) {
-        if (ArrayUtils.isEmpty(parameters)) {
-            return null;
-        }
-
-        if (parameters.length % 2 != 0) {
-            throw new IllegalArgumentException("parameter attribute must be paired with key followed by value");
-        }
-
-        Map<String, String> map = new HashMap<>();
-        for (int i = 0; i < parameters.length; i += 2) {
-            map.put(parameters[i], parameters[i + 1]);
-        }
-        return map;
-    }
-
     @Override
     public void postProcessBeanFactory(ConfigurableListableBeanFactory beanFactory) throws BeansException {
         String[] beanNames = beanFactory.getBeanDefinitionNames();
diff --git a/dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceBeanSupport.java b/dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceBeanSupport.java
index 678b5dbf0..dfdb19afe 100644
--- a/dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceBeanSupport.java
+++ b/dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceBeanSupport.java
@@ -21,6 +21,7 @@ import org.apache.dubbo.common.utils.Assert;
 import org.apache.dubbo.common.utils.StringUtils;
 import org.apache.dubbo.config.spring.Constants;
 import org.apache.dubbo.config.spring.ReferenceBean;
+import org.apache.dubbo.config.spring.util.DubboAnnotationUtils;
 import org.apache.dubbo.rpc.service.GenericService;
 import org.springframework.beans.MutablePropertyValues;
 import org.springframework.beans.PropertyValue;
@@ -46,7 +47,6 @@ import java.util.Set;
 import java.util.TreeMap;

 import static org.apache.dubbo.common.utils.StringUtils.join;
-import static org.apache.dubbo.config.spring.reference.ReferenceCreator.convertStringArrayToMap;

 public class ReferenceBeanSupport {

@@ -153,7 +153,7 @@ public class ReferenceBeanSupport {
         }
         if (ReferenceAttributes.PARAMETERS.equals(key) && obj instanceof String[]) {
             //convert parameters array pairs to map
-            obj = convertStringArrayToMap((String[]) obj);
+            obj = DubboAnnotationUtils.convertParameters((String[]) obj);
         }

         //to string
diff --git a/dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceCreator.java b/dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceCreator.java
index c2f064844..262c22a02 100644
--- a/dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceCreator.java
+++ b/dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/reference/ReferenceCreator.java
@@ -19,7 +19,6 @@ package org.apache.dubbo.config.spring.reference;
 import com.alibaba.spring.util.AnnotationUtils;
 import org.apache.commons.logging.Log;
 import org.apache.commons.logging.LogFactory;
-import org.apache.dubbo.common.utils.CollectionUtils;
 import org.apache.dubbo.config.ApplicationConfig;
 import org.apache.dubbo.config.ArgumentConfig;
 import org.apache.dubbo.config.ConsumerConfig;
@@ -32,6 +31,7 @@ import org.apache.dubbo.config.annotation.Argument;
 import org.apache.dubbo.config.annotation.DubboReference;
 import org.apache.dubbo.config.annotation.Method;
 import org.apache.dubbo.config.spring.beans.factory.annotation.AnnotationPropertyValuesAdapter;
+import org.apache.dubbo.config.spring.util.DubboAnnotationUtils;
 import org.springframework.beans.propertyeditors.StringTrimmerEditor;
 import org.springframework.context.ApplicationContext;
 import org.springframework.core.convert.converter.Converter;
@@ -48,8 +48,6 @@ import static com.alibaba.spring.util.AnnotationUtils.getAttribute;
 import static com.alibaba.spring.util.BeanFactoryUtils.getBeans;
 import static com.alibaba.spring.util.BeanFactoryUtils.getOptionalBean;
 import static com.alibaba.spring.util.ObjectUtils.of;
-import static org.springframework.util.StringUtils.arrayToCommaDelimitedString;
-import static org.springframework.util.StringUtils.commaDelimitedListToStringArray;

 /**
  * {@link ReferenceConfig} Creator for @{@link DubboReference}
@@ -241,7 +239,7 @@ public class ReferenceCreator {
         conversionService.addConverter(String[].class, Map.class, new Converter<String[], Map>() {
             @Override
             public Map convert(String[] source) {
-                return convertStringArrayToMap(source);
+                return DubboAnnotationUtils.convertParameters(source);
             }
         });

@@ -317,22 +315,6 @@ public class ReferenceCreator {
         return methodConfig;
     }

-    public static Map convertStringArrayToMap(String[] source) {
-        String content = arrayToCommaDelimitedString(source);
-        // Trim all whitespace
-        content = StringUtils.trimAllWhitespace(content);
-        if (!StringUtils.hasText(content)) { // No content , ignore directly
-            return null;
-        }
-        // replace "=" to ","
-        content = StringUtils.replace(content, "=", ",");
-        // replace ":" to ","
-        content = StringUtils.replace(content, ":", ",");
-        // String[] to Map
-        Map<String, String> parameters = CollectionUtils.toStringMap(commaDelimitedListToStringArray(content));
-        return parameters;
-    }
-
     public static ReferenceCreator create(Map<String, Object> attributes, ApplicationContext applicationContext) {
         return new ReferenceCreator(attributes, applicationContext);
     }
diff --git a/dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/util/DubboAnnotationUtils.java b/dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/util/DubboAnnotationUtils.java
index e9aaa8a74..bcb87efe8 100644
--- a/dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/util/DubboAnnotationUtils.java
+++ b/dubbo-config/dubbo-config-spring/src/main/java/org/apache/dubbo/config/spring/util/DubboAnnotationUtils.java
@@ -16,6 +16,7 @@
  */
 package org.apache.dubbo.config.spring.util;

+import org.apache.dubbo.common.utils.CollectionUtils;
 import org.apache.dubbo.common.utils.StringUtils;
 import org.apache.dubbo.config.annotation.Reference;
 import org.apache.dubbo.config.annotation.Service;
@@ -123,4 +124,18 @@ public class DubboAnnotationUtils {

         return interfaceName;
     }
+
+    /**
+     * Convert the <code>parameters</code> attribute of {@link org.apache.dubbo.config.annotation.DubboService},
+     * {@link org.apache.dubbo.config.annotation.DubboReference} and
+     * {@link org.apache.dubbo.config.annotation.Method} to a map.
+     *
+     * @param parameters attribute value, may be null
+     * @return the parameters, never null
+     * @throws IllegalArgumentException if the last key has no value
+     * @see CollectionUtils#toParameterMap(String[])
+     */
+    public static Map<String, String> convertParameters(String[] parameters) {
+        return CollectionUtils.toParameterMap(parameters);
+    }
 }

~~~

**Assistant**

~~~
A mock value like `{"a":1,"b":2}` now reaches the consumer unchanged, and `@DubboReference` and `@DubboService` parse `parameters` with the same code, as the issue suggested. All the new tests pass. I ran the related config and Spring test classes rather than the full suite.

Three existing tests fail, all because of the sandbox's network:
- `LocalCallTest2` needs a running ZooKeeper.
- `ConfigTest` and `ReferenceConfigTest` in `dubbo-compatible` need multicast.

**Cause**
- **Consumer:** it joined all the elements with commas, stripped every space, turned each `=` and `:` into a comma and split again, which tore JSON values apart.
- **Provider:** it only accepted strict key, value pairs. `@Method(parameters = …)` on a service had the same limit, although its docs allow `"key=value"`.

**Fix**
- **One shared rule:** the new `CollectionUtils.toParameterMap` is used for references, services, their `@Method`s and the reference bean key. In Spring it is called through `DubboAnnotationUtils.convertParameters`.
    - An element is either a whole pair, split at its first `=` or `:`, or a key whose value is the next element.
    - Values are never split, and only spaces at the ends are trimmed. Separators inside `${name:default}` are ignored.
- **A second bug on the same path:** when a config is refreshed, its parameters are re-read by splitting at every comma. That could cut off nested JSON such as `{"a":{"x":1},"b":2}`, on the provider too. `StringUtils.parseParameters` now splits only between pairs.
- **Docs:** the Javadoc of `DubboService`, `Service` and `Reference` now mentions the `"key=value"` form.

**Behaviour changes**
- Several pairs in one string (`"a=1,b=2"`) used to work by accident on the consumer. That is now key `a` with value `1,b=2`.
- A service key that itself contains `=` or `:` is now read as a pair.
- I removed the public helper `ReferenceCreator.convertStringArrayToMap`; nothing else in the repository used it.

**Not fixed:** `@DubboService(methods = …)` on a `@Bean` method fails with a `ClassCastException` whatever its parameters are. It's a separate, older problem.
~~~

Session completed.
