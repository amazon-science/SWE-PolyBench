# apache__dubbo-5356

Local evaluation result: resolved.

Submitted patch SHA-256: `63ac56c782f278f6ec2f3e76afc8a73865a87a7cb416b30426795723458168df`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; for f in dubbo-cluster/src/main/java/org/apache/dubbo/rpc/cluster/router/script/ScriptRouter.java dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java dubbo-common/src/main/java/org/apache/dubbo/common/json/GenericJSONConverter.java dubbo-common/src/main/java/org/apache/dubbo/common/utils/ReflectUtils.java dubbo-common/src/main/java/org/apache/dubbo/rpc/model/ApplicationModel.java dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java dubbo-container/dubbo-container-api/src/main/java/org/apache/dubbo/container/Main.java dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/report/support/AbstractMetadataReport.java dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/BaseWritableMetadataService.java dubbo-metadata/dubbo-metadata-definition-protobuf/src/main/java/org/apache/dubbo/metadata/definition/protobuf/ProtobufTypeBuilder.java dubbo-monitor/dubbo-monitor-api/src/main/java/org/apache/dubbo/monitor/support/AbstractMonitorFactory.java dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/DubboLogo.java dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/Server.java dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/QosProcessHandler.java dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/TelnetProcessHandler.java dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/server/handler/TelnetProcessHandlerTest.java dubbo-remoting/dubbo-remoting-http/src/main/java/org/apache/dubbo/remoting/http/servlet/DispatcherServlet.java dubbo-remoting/dubbo-remoting-netty4/src/main/java/org/apache/dubbo/remoting/transport/netty4/NettyClient.java dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/DeprecatedFilter.java dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/CallbackServiceCodec.java dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/filter/TraceFilter.java dubbo-rpc/dubbo-rpc-native-thrift/src/main/java/org/apache/dubbo/rpc/protocol/nativethrift/ThriftProtocol.java dubbo-serialization/dubbo-serialization-fst/src/main/java/org/apache/dubbo/common/serialize/fst/FstFactory.java; do echo "== $f"; grep -nE '^\s.*\bstatic\b[^(]*(=|;)' $f; done
~~~

#### 2. bash

~~~
echo ALL; grep -rnE '^\s+[a-z ]*\bstatic\b[^(=]*\s[a-z][A-Za-z0-9]*\s*(=|;)' --include=*.java . | grep -w final | grep -vE '\blogger\b|\blog\b|import'
~~~

**Result 1**

~~~
exit code 0, 1.2s
0438ee72b optimize : put single-quotes around ':' to use the faster "indexOf(char)" method. (#5585)
36fde9e3e optimize : optimize document specifications (#5587)
901c4632c check the metadataServiceExporter when exec ShutdownHookCallbacks (#5650)
== dubbo-cluster/src/main/java/org/apache/dubbo/rpc/cluster/router/script/ScriptRouter.java
53:    public static final String NAME = "SCRIPT_ROUTER";
54:    private static final int SCRIPT_ROUTER_DEFAULT_PRIORITY = 0;
55:    private static final Logger logger = LoggerFactory.getLogger(ScriptRouter.class);
57:    private static final Map<String, ScriptEngine> engines = new ConcurrentHashMap<>();
== dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java
80:    public static final String CONFIG_CENTER_DIR_PARAM_NAME = PARAM_NAME_PREFIX + "dir";
82:    public static final String CONFIG_CENTER_ENCODING_PARAM_NAME = PARAM_NAME_PREFIX + "encoding";
84:    public static final String DEFAULT_CONFIG_CENTER_DIR_PATH = System.getProperty("user.home") + File.separator
87:    public static final int DEFAULT_THREAD_POOL_SIZE = 1;
89:    public static final String DEFAULT_CONFIG_CENTER_ENCODING = "UTF-8";
91:    private static final WatchEvent.Kind[] INTEREST_PATH_KINDS = of(ENTRY_CREATE, ENTRY_DELETE, ENTRY_MODIFY);
96:    private static final String POLLING_WATCH_SERVICE_CLASS_NAME = "sun.nio.fs.PollingWatchService";
98:    private static final int THREAD_POOL_SIZE = 1;
103:    private static final Log logger = LogFactory.getLog(FileSystemDynamicConfiguration.class);
110:    private static final Map<String, ConfigChangeType> CONFIG_CHANGE_TYPES_MAP =
120:    private static final Optional<WatchService> watchService;
127:    private static final boolean basedPoolingWatchService;
129:    private static final WatchEvent.Modifier[] modifiers;
134:    private static final Integer delay;
142:    private static final ThreadPoolExecutor watchEventsLoopThreadPool;
== dubbo-common/src/main/java/org/apache/dubbo/common/json/GenericJSONConverter.java
38:    private static final String DATE_FORMAT = "yyyy-MM-dd HH:mm:ss";
39:    private static final Map<Class<?>, Encoder> GlobalEncoderMap = new HashMap<Class<?>, Encoder>();
40:    private static final Map<Class<?>, Decoder> GlobalDecoderMap = new HashMap<Class<?>, Decoder>();
== dubbo-common/src/main/java/org/apache/dubbo/common/utils/ReflectUtils.java
67:    public static final char JVM_VOID = 'V';
72:    public static final char JVM_BOOLEAN = 'Z';
77:    public static final char JVM_BYTE = 'B';
82:    public static final char JVM_CHAR = 'C';
87:    public static final char JVM_DOUBLE = 'D';
92:    public static final char JVM_FLOAT = 'F';
97:    public static final char JVM_INT = 'I';
102:    public static final char JVM_LONG = 'J';
107:    public static final char JVM_SHORT = 'S';
109:    public static final Class<?>[] EMPTY_CLASS_ARRAY = new Class<?>[0];
111:    public static final String JAVA_IDENT_REGEX = "(?:[_$a-zA-Z][_$a-zA-Z0-9]*)";
113:    public static final String JAVA_NAME_REGEX = "(?:" + JAVA_IDENT_REGEX + "(?:\\." + JAVA_IDENT_REGEX + ")*)";
115:    public static final String CLASS_DESC = "(?:L" + JAVA_IDENT_REGEX + "(?:\\/" + JAVA_IDENT_REGEX + ")*;)";
117:    public static final String ARRAY_DESC = "(?:\\[+(?:(?:[VZBCDFIJS])|" + CLASS_DESC + "))";
119:    public static final String DESC_REGEX = "(?:(?:[VZBCDFIJS])|" + CLASS_DESC + "|" + ARRAY_DESC + ")";
121:    public static final Pattern DESC_PATTERN = Pattern.compile(DESC_REGEX);
123:    public static final String METHOD_DESC_REGEX = "(?:(" + JAVA_IDENT_REGEX + ")?\\((" + DESC_REGEX + "*)\\)(" + DESC_REGEX + ")?)";
125:    public static final Pattern METHOD_DESC_PATTERN = Pattern.compile(METHOD_DESC_REGEX);
127:    public static final Pattern GETTER_METHOD_DESC_PATTERN = Pattern.compile("get([A-Z][_a-zA-Z0-9]*)\\(\\)(" + DESC_REGEX + ")");
129:    public static final Pattern SETTER_METHOD_DESC_PATTERN = Pattern.compile("set([A-Z][_a-zA-Z0-9]*)\\((" + DESC_REGEX + ")\\)V");
131:    public static final Pattern IS_HAS_CAN_METHOD_DESC_PATTERN = Pattern.compile("(?:is|has|can)([A-Z][_a-zA-Z0-9]*)\\(\\)Z");
133:    private static final ConcurrentMap<String, Class<?>> DESC_CLASS_CACHE = new ConcurrentHashMap<String, Class<?>>();
135:    private static final ConcurrentMap<String, Class<?>> NAME_CLASS_CACHE = new ConcurrentHashMap<String, Class<?>>();
137:    private static final ConcurrentMap<String, Method> Signature_METHODS_CACHE = new ConcurrentHashMap<String, Method>();
139:    private static Map<Class<?>, Object> primitiveDefaults = new HashMap<>();
== dubbo-common/src/main/java/org/apache/dubbo/rpc/model/ApplicationModel.java
47:    protected static final Logger LOGGER = LoggerFactory.getLogger(ApplicationModel.class);
48:    public static final String NAME = "application";
50:    private static AtomicBoolean INIT_FLAG = new AtomicBoolean(false);
78:    private static final ExtensionLoader<FrameworkExt> loader = ExtensionLoader.getExtensionLoader(FrameworkExt.class);
108:    private static String application;
== dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java
105:    public static final Logger logger = LoggerFactory.getLogger(ServiceConfig.class);
110:    private static final Map<String, Integer> RANDOM_PORT_MAP = new HashMap<String, Integer>();
115:    private static final ScheduledExecutorService DELAY_EXPORT_EXECUTOR = Executors.newSingleThreadScheduledExecutor(new NamedThreadFactory("DubboServiceDelayExporter", true));
117:    private static final Protocol protocol = ExtensionLoader.getExtensionLoader(Protocol.class).getAdaptiveExtension();
123:    private static final ProxyFactory PROXY_FACTORY = ExtensionLoader.getExtensionLoader(ProxyFactory.class).getAdaptiveExtension();
== dubbo-container/dubbo-container-api/src/main/java/org/apache/dubbo/container/Main.java
42:    public static final String CONTAINER_KEY = "dubbo.container";
44:    public static final String SHUTDOWN_HOOK_KEY = "dubbo.shutdown.hook";
46:    private static final Logger logger = LoggerFactory.getLogger(Main.class);
48:    private static final ExtensionLoader<Container> loader = ExtensionLoader.getExtensionLoader(Container.class);
50:    private static final ReentrantLock LOCK = new ReentrantLock();
52:    private static final Condition STOP = LOCK.newCondition();
== dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/report/support/AbstractMetadataReport.java
82:    protected final static String DEFAULT_ROOT = "dubbo";
84:    private static final int ONE_DAY_IN_MIll = 60 * 24 * 60 * 1000;
85:    private static final int FOUR_HOURS_IN_MIll = 60 * 4 * 60 * 1000;
== dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/BaseWritableMetadataService.java
40:    static ConcurrentNavigableMap<String, SortedSet<URL>> exportedServiceURLs = new ConcurrentSkipListMap<>();
51:    final static ConcurrentNavigableMap<String, SortedSet<URL>> subscribedServiceURLs = new ConcurrentSkipListMap<>();
53:    final static ConcurrentNavigableMap<String, String> serviceDefinitions = new ConcurrentSkipListMap<>();
== dubbo-metadata/dubbo-metadata-definition-protobuf/src/main/java/org/apache/dubbo/metadata/definition/protobuf/ProtobufTypeBuilder.java
41:    private static final Pattern MAP_PATTERN = Pattern.compile("^java\\.util\\.Map<(\\S+), (\\S+)>$");
42:    private static final Pattern LIST_PATTERN = Pattern.compile("^java\\.util\\.List<(\\S+)>$");
43:    private static final List<String> list = null;
48:    private static Type STRING_LIST_TYPE;
== dubbo-monitor/dubbo-monitor-api/src/main/java/org/apache/dubbo/monitor/support/AbstractMonitorFactory.java
46:    private static final Logger logger = LoggerFactory.getLogger(AbstractMonitorFactory.class);
51:    private static final ReentrantLock LOCK = new ReentrantLock();
56:    private static final Map<String, Monitor> MONITORS = new ConcurrentHashMap<String, Monitor>();
58:    private static final Map<String, CompletableFuture<Monitor>> FUTURES = new ConcurrentHashMap<String, CompletableFuture<Monitor>>();
63:    private static final ExecutorService executor = new ThreadPoolExecutor(0, 10, 60L, TimeUnit.SECONDS, new SynchronousQueue<Runnable>(), new NamedThreadFactory("DubboMonitorCreator", true));
== dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/DubboLogo.java
20:    public static final String dubbo =
== dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/Server.java
45:    private static final Logger logger = LoggerFactory.getLogger(Server.class);
46:    private static final Server INSTANCE = new Server();
== dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/QosProcessHandler.java
46:    public static final String prompt = "dubbo>";
== dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/TelnetProcessHandler.java
38:    private static final Logger log = LoggerFactory.getLogger(TelnetProcessHandler.class);
39:    private static CommandExecutor commandExecutor = new DefaultCommandExecutor();
== dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/server/handler/TelnetProcessHandlerTest.java
== dubbo-remoting/dubbo-remoting-http/src/main/java/org/apache/dubbo/remoting/http/servlet/DispatcherServlet.java
34:    private static final long serialVersionUID = 5766349180380479888L;
35:    private static final Map<Integer, HttpHandler> handlers = new ConcurrentHashMap<Integer, HttpHandler>();
36:    private static DispatcherServlet INSTANCE;
== dubbo-remoting/dubbo-remoting-netty4/src/main/java/org/apache/dubbo/remoting/transport/netty4/NettyClient.java
54:    private static final Logger logger = LoggerFactory.getLogger(NettyClient.class);
58:    private static final EventLoopGroup eventLoopGroup = eventLoopGroup(Constants.DEFAULT_IO_THREADS, "NettyClientWorker");
60:    private static final String SOCKS_PROXY_HOST = "socksProxyHost";
62:    private static final String SOCKS_PROXY_PORT = "socksProxyPort";
64:    private static final String DEFAULT_SOCKS_PROXY_PORT = "1080";
== dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/DeprecatedFilter.java
43:    private static final Logger LOGGER = LoggerFactory.getLogger(DeprecatedFilter.class);
45:    private static final Set<String> logged = new ConcurrentHashSet<String>();
== dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/CallbackServiceCodec.java
56:    private static final Logger logger = LoggerFactory.getLogger(CallbackServiceCodec.class);
58:    private static final ProxyFactory PROXY_FACTORY = ExtensionLoader.getExtensionLoader(ProxyFactory.class).getAdaptiveExtension();
59:    private static final DubboProtocol protocol = DubboProtocol.getDubboProtocol();
60:    private static final byte CALLBACK_NONE = 0x0;
61:    private static final byte CALLBACK_CREATE = 0x1;
62:    private static final byte CALLBACK_DESTROY = 0x2;
63:    private static final String INV_ATT_CALLBACK_KEY = "sys_callback_arg-";
== dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/filter/TraceFilter.java
48:    private static final Logger logger = LoggerFactory.getLogger(TraceFilter.class);
50:    private static final String TRACE_MAX = "trace.max";
52:    private static final String TRACE_COUNT = "trace.count";
54:    private static final ConcurrentMap<String, Set<Channel>> tracers = new ConcurrentHashMap<>();
== dubbo-rpc/dubbo-rpc-native-thrift/src/main/java/org/apache/dubbo/rpc/protocol/nativethrift/ThriftProtocol.java
51:    public static final int DEFAULT_PORT = 40880;
53:    public static final String NAME = "native-thrift";
54:    public static final String THRIFT_IFACE = "$Iface";
55:    public static final String THRIFT_PROCESSOR = "$Processor";
56:    public static final String THRIFT_CLIENT = "$Client";
58:    private static final Map<String, TServer> serverMap = new HashMap<>();
== dubbo-serialization/dubbo-serialization-fst/src/main/java/org/apache/dubbo/common/serialize/fst/FstFactory.java
33:    private static final FstFactory factory = new FstFactory();

~~~

**Result 2**

~~~
exit code 0, 0.8s
ALL
./dubbo-remoting/dubbo-remoting-netty/src/test/java/org/apache/dubbo/remoting/transport/netty/World.java:26:    private static final long serialVersionUID = 8563900571013747774L;
./dubbo-remoting/dubbo-remoting-netty/src/test/java/org/apache/dubbo/remoting/transport/netty/Hello.java:26:    private static final long serialVersionUID = 8563900571013747774L;
./dubbo-remoting/dubbo-remoting-netty4/src/main/java/org/apache/dubbo/remoting/transport/netty4/NettyClient.java:58:    private static final EventLoopGroup eventLoopGroup = eventLoopGroup(Constants.DEFAULT_IO_THREADS, "NettyClientWorker");
./dubbo-remoting/dubbo-remoting-netty4/src/test/java/org/apache/dubbo/remoting/transport/netty4/World.java:26:    private static final long serialVersionUID = 8563900571013747774L;
./dubbo-remoting/dubbo-remoting-netty4/src/test/java/org/apache/dubbo/remoting/transport/netty4/ReplierDispatcherTest.java:124:        private static final long serialVersionUID = -4666580993978548778L;
./dubbo-remoting/dubbo-remoting-netty4/src/test/java/org/apache/dubbo/remoting/transport/netty4/ReplierDispatcherTest.java:141:        private static final long serialVersionUID = 7193122183120113947L;
./dubbo-remoting/dubbo-remoting-netty4/src/test/java/org/apache/dubbo/remoting/transport/netty4/RpcMessage.java:26:    private static final long serialVersionUID = -5148079121106659095L;
./dubbo-remoting/dubbo-remoting-netty4/src/test/java/org/apache/dubbo/remoting/transport/netty4/Hello.java:26:    private static final long serialVersionUID = 753429849957096150L;
./dubbo-remoting/dubbo-remoting-netty4/src/test/java/org/apache/dubbo/remoting/transport/netty4/MockResult.java:26:    private static final long serialVersionUID = -3630485157441794463L;
./dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/TimeoutException.java:31:    private static final long serialVersionUID = 3122966731958222692L;
./dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/transport/ExceedPayloadLimitException.java:22:    private static final long serialVersionUID = -1112322085391551410L;
./dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/ExecutionException.java:28:    private static final long serialVersionUID = -2531085236111056860L;
./dubbo-remoting/dubbo-remoting-api/src/main/java/org/apache/dubbo/remoting/RemotingException.java:34:    private static final long serialVersionUID = -3160452149606778709L;
./dubbo-remoting/dubbo-remoting-api/src/test/java/org/apache/dubbo/remoting/exchange/support/DefaultFutureTest.java:35:    private static final AtomicInteger index = new AtomicInteger();
./dubbo-remoting/dubbo-remoting-api/src/test/java/org/apache/dubbo/remoting/codec/TelnetCodecTest.java:345:        private static final long serialVersionUID = 3362088148941547337L;
./dubbo-remoting/dubbo-remoting-api/src/test/java/org/apache/dubbo/remoting/handler/HeaderExchangeHandlerTest.java:198:        private static final long serialVersionUID = 1L;
./dubbo-remoting/dubbo-remoting-api/src/test/java/org/apache/dubbo/remoting/handler/WrappedChannelHandlerTest.java:144:        private static final long serialVersionUID = -7541893754900723624L;
./dubbo-remoting/dubbo-remoting-mina/src/test/java/org/apache/remoting/transport/mina/World.java:26:    private static final long serialVersionUID = 8563900571013747774L;
./dubbo-remoting/dubbo-remoting-mina/src/test/java/org/apache/remoting/transport/mina/Hello.java:26:    private static final long serialVersionUID = 8563900571013747774L;
./dubbo-remoting/dubbo-remoting-http/src/main/java/org/apache/dubbo/remoting/http/servlet/DispatcherServlet.java:34:    private static final long serialVersionUID = 5766349180380479888L;
./dubbo-remoting/dubbo-remoting-http/src/main/java/org/apache/dubbo/remoting/http/servlet/DispatcherServlet.java:35:    private static final Map<Integer, HttpHandler> handlers = new ConcurrentHashMap<Integer, HttpHandler>();
./dubbo-rpc/dubbo-rpc-native-thrift/src/main/java/org/apache/dubbo/rpc/protocol/nativethrift/ThriftProtocol.java:58:    private static final Map<String, TServer> serverMap = new HashMap<>();
./dubbo-rpc/dubbo-rpc-native-thrift/src/test/java/org/apache/dubbo/rpc/protocol/nativethrift/DemoService.java:981:      private static final java.util.Map<String, _Fields> byName = new java.util.HashMap<String, _Fields>();
./dubbo-rpc/dubbo-rpc-native-thrift/src/test/java/org/apache/dubbo/rpc/protocol/nativethrift/DemoService.java:1036:    public static final java.util.Map<_Fields, org.apache.thrift.meta_data.FieldMetaData> metaDataMap;
./dubbo-rpc/dubbo-rpc-native-thrift/src/test/java/org/apache/dubbo/rpc/protocol/nativethrift/DemoService.java:1336:      private static final java.util.Map<String, _Fields> byName = new java.util.HashMap<String, _Fields>();
./dubbo-rpc/dubbo-rpc-native-thrift/src/test/java/org/apache/dubbo/rpc/protocol/nativethrift/DemoService.java:1391:    public static final java.util.Map<_Fields, org.apache.thrift.meta_data.FieldMetaData> metaDataMap;
./dubbo-rpc/dubbo-rpc-native-thrift/src/test/java/org/apache/dubbo/rpc/protocol/nativethrift/DemoService.java:1698:      private static final java.util.Map<String, _Fields> byName = new java.util.HashMap<String, _Fields>();
./dubbo-rpc/dubbo-rpc-native-thrift/src/test/java/org/apache/dubbo/rpc/protocol/nativethrift/DemoService.java:1755:    public static final java.util.Map<_Fields, org.apache.thrift.meta_data.FieldMetaData> metaDataMap;
./dubbo-rpc/dubbo-rpc-native-thrift/src/test/java/org/apache/dubbo/rpc/protocol/nativethrift/DemoService.java:2050:      private static final java.util.Map<String, _Fields> byName = new java.util.HashMap<String, _Fields>();
./dubbo-rpc/dubbo-rpc-native-thrift/src/test/java/org/apache/dubbo/rpc/protocol/nativethrift/DemoService.java:2107:    public static final java.util.Map<_Fields, org.apache.thrift.meta_data.FieldMetaData> metaDataMap;
./dubbo-rpc/dubbo-rpc-native-thrift/src/test/java/org/apache/dubbo/rpc/protocol/nativet
...[32582 characters omitted]...
inal List<String> list = null;
./dubbo-metadata/dubbo-metadata-definition-protobuf/src/test/java/org/apache/dubbo/metadata/definition/protobuf/model/GooglePB.java:316:  private static final long serialVersionUID = 0L;
./dubbo-metadata/dubbo-metadata-definition-protobuf/src/test/java/org/apache/dubbo/metadata/definition/protobuf/model/GooglePB.java:2386:  private static final long serialVersionUID = 0L;
./dubbo-metadata/dubbo-metadata-definition-protobuf/src/test/java/org/apache/dubbo/metadata/definition/protobuf/model/GooglePB.java:3147:  private static final long serialVersionUID = 0L;
./dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/QosProcessHandler.java:46:    public static final String prompt = "dubbo>";
./dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/DubboLogo.java:20:    public static final String dubbo =
./dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/legacy/service/generic/DemoException.java:26:    private static final long serialVersionUID = -8213943026163641747L;
./dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/legacy/service/generic/User.java:28:    private static final long serialVersionUID = 1L;
./dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/legacy/service/Person.java:26:    private static final long serialVersionUID = 1L;
./dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/legacy/service/Man.java:27:    private static final long serialVersionUID = 1L;
./dubbo-plugin/dubbo-auth/src/main/java/org/apache/dubbo/auth/exception/AccessKeyNotFoundException.java:26:    private static final long serialVersionUID = 7106108446396804404L;
./dubbo-common/src/main/java/org/apache/dubbo/event/Event.java:28:    private static final long serialVersionUID = -1704315605423947137L;
./dubbo-common/src/main/java/org/apache/dubbo/config/ModuleConfig.java:33:    private static final long serialVersionUID = 5508512956753757169L;
./dubbo-common/src/main/java/org/apache/dubbo/config/ArgumentConfig.java:31:    private static final long serialVersionUID = -2165482463925213595L;
./dubbo-common/src/main/java/org/apache/dubbo/config/ConsumerConfig.java:28:    private static final long serialVersionUID = 2827274711143680600L;
./dubbo-common/src/main/java/org/apache/dubbo/config/AbstractMethodConfig.java:30:    private static final long serialVersionUID = 1L;
./dubbo-common/src/main/java/org/apache/dubbo/config/ProviderConfig.java:33:    private static final long serialVersionUID = 6913423882496634749L;
./dubbo-common/src/main/java/org/apache/dubbo/config/RegistryConfig.java:38:    private static final long serialVersionUID = 5508512956753757169L;
./dubbo-common/src/main/java/org/apache/dubbo/config/ServiceConfigBase.java:44:    private static final long serialVersionUID = 3033787999037024738L;
./dubbo-common/src/main/java/org/apache/dubbo/config/AbstractInterfaceConfig.java:53:    private static final long serialVersionUID = -1559314110797223229L;
./dubbo-common/src/main/java/org/apache/dubbo/config/ProtocolConfig.java:35:    private static final long serialVersionUID = 6913423882496634749L;
./dubbo-common/src/main/java/org/apache/dubbo/config/ApplicationConfig.java:58:    private static final long serialVersionUID = 5508512956753757169L;
./dubbo-common/src/main/java/org/apache/dubbo/config/MonitorConfig.java:32:    private static final long serialVersionUID = -1184681514659198203L;
./dubbo-common/src/main/java/org/apache/dubbo/config/MetricsConfig.java:27:    private static final long serialVersionUID = -9089919311611546383L;
./dubbo-common/src/main/java/org/apache/dubbo/config/MetadataReportConfig.java:36:    private static final long serialVersionUID = 55233L;
./dubbo-common/src/main/java/org/apache/dubbo/config/MethodConfig.java:42:    private static final long serialVersionUID = 884908855422675941L;
./dubbo-common/src/main/java/org/apache/dubbo/config/ReferenceConfigBase.java:43:    private static final long serialVersionUID = -5864351140409987595L;
./dubbo-common/src/main/java/org/apache/dubbo/config/AbstractConfig.java:59:    private static final long serialVersionUID = 4267533505537413570L;
./dubbo-common/src/main/java/org/apache/dubbo/config/AbstractServiceConfig.java:36:    private static final long serialVersionUID = 1L;
./dubbo-common/src/main/java/org/apache/dubbo/config/AbstractReferenceConfig.java:35:    private static final long serialVersionUID = -2786526984373031126L;
./dubbo-common/src/main/java/org/apache/dubbo/common/utils/LRUCache.java:25:    private static final long serialVersionUID = -5167631809472116969L;
./dubbo-common/src/main/java/org/apache/dubbo/common/utils/Log.java:24:    private static final long serialVersionUID = -534113138054377073L;
./dubbo-common/src/main/java/org/apache/dubbo/common/utils/DefaultPage.java:29:    private static final long serialVersionUID = 1099331838954070419L;
./dubbo-common/src/main/java/org/apache/dubbo/common/utils/ConcurrentHashSet.java:28:    private static final long serialVersionUID = -8672117787651310382L;
./dubbo-common/src/main/java/org/apache/dubbo/common/utils/AtomicPositiveInteger.java:23:    private static final long serialVersionUID = -3038533876489105940L;
./dubbo-common/src/main/java/org/apache/dubbo/common/json/ParseException.java:24:    private static final long serialVersionUID = 8611884051738966316L;
./dubbo-common/src/main/java/org/apache/dubbo/common/bytecode/NoSuchMethodException.java:24:    private static final long serialVersionUID = -2725364246023268766L;
./dubbo-common/src/main/java/org/apache/dubbo/common/bytecode/NoSuchPropertyException.java:24:    private static final long serialVersionUID = -2725364246023268766L;
./dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java:120:    private static final Optional<WatchService> watchService;
./dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java:127:    private static final boolean basedPoolingWatchService;
./dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java:129:    private static final WatchEvent.Modifier[] modifiers;
./dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java:134:    private static final Integer delay;
./dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java:142:    private static final ThreadPoolExecutor watchEventsLoopThreadPool;
./dubbo-common/src/main/java/org/apache/dubbo/common/threadpool/support/eager/TaskQueue.java:33:    private static final long serialVersionUID = -2635853580887179627L;
./dubbo-common/src/main/java/org/apache/dubbo/common/URL.java:93:    private static final long serialVersionUID = -1985165475234910535L;
./dubbo-common/src/main/java/org/apache/dubbo/common/beanutil/JavaBeanDescriptor.java:27:    private static final long serialVersionUID = -8505586483570518029L;
./dubbo-common/src/main/java/org/apache/dubbo/rpc/model/ApplicationModel.java:78:    private static final ExtensionLoader<FrameworkExt> loader = ExtensionLoader.getExtensionLoader(FrameworkExt.class);
./dubbo-common/src/main/java/org/apache/dubbo/rpc/service/GenericException.java:28:    private static final long serialVersionUID = -1182299763306599962L;
./dubbo-common/src/test/java/org/apache/dubbo/common/json/MyException.java:21:    private static final long serialVersionUID = 2905707783883694687L;
./dubbo-common/src/test/java/org/apache/dubbo/common/config/configcenter/ConfigChangedEventTest.java:31:    private static final String key = "k";
./dubbo-common/src/test/java/org/apache/dubbo/common/config/configcenter/ConfigChangedEventTest.java:33:    private static final String group = "g";
./dubbo-common/src/test/java/org/apache/dubbo/common/config/configcenter/ConfigChangedEventTest.java:35:    private static final String content = "c";
./dubbo-common/src/test/java/org/apache/dubbo/common/concurrent/CompletableFutureTaskTest.java:41:    private static final ExecutorService executor = new ThreadPoolExecutor(0, 10, 60L, TimeUnit.SECONDS, new SynchronousQueue<Runnable>(), new NamedThreadFactory("DubboMonitorCreator", true));
./dubbo-common/src/test/java/org/apache/dubbo/common/model/person/FullAddress.java:23:    private static final long serialVersionUID = 5163979984269419831L;
./dubbo-common/src/test/java/org/apache/dubbo/common/model/person/BigPerson.java:22:    private static final long serialVersionUID = 1L;
./dubbo-common/src/test/java/org/apache/dubbo/common/model/person/PersonInfo.java:23:    private static final long serialVersionUID = 7443011149612231882L;
./dubbo-common/src/test/java/org/apache/dubbo/common/model/person/Phone.java:23:    private static final long serialVersionUID = 4399060521859707703L;
./dubbo-common/src/test/java/org/apache/dubbo/common/model/SerializablePerson.java:23:    private static final long serialVersionUID = 1L;
./dubbo-common/src/test/java/org/apache/dubbo/common/model/media/Image.java:21:    private static final long serialVersionUID = 1L;
./dubbo-common/src/test/java/org/apache/dubbo/rpc/model/person/FullAddress.java:23:    private static final long serialVersionUID = 5163979984269419831L;
./dubbo-common/src/test/java/org/apache/dubbo/rpc/model/person/BigPerson.java:22:    private static final long serialVersionUID = 1L;
./dubbo-common/src/test/java/org/apache/dubbo/rpc/model/person/PersonInfo.java:23:    private static final long serialVersionUID = 7443011149612231882L;
./dubbo-common/src/test/java/org/apache/dubbo/rpc/model/person/Phone.java:23:    private static final long serialVersionUID = 4399060521859707703L;
./dubbo-common/src/test/java/org/apache/dubbo/rpc/model/SerializablePerson.java:23:    private static final long serialVersionUID = 1L;
./dubbo-common/src/test/java/org/apache/dubbo/rpc/model/media/Image.java:21:    private static final long serialVersionUID = 1L;

~~~

#### 3. bash

~~~
P='engines|watchService|basedPoolingWatchService|modifiers|delay|watchEventsLoopThreadPool'
c(){ echo "== $2"; grep -nwE "$1" "$2"; }
c engines dubbo-cluster/src/main/java/org/apache/dubbo/rpc/cluster/router/script/ScriptRouter.java
c "$P" dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java
c 'GlobalEncoderMap|GlobalDecoderMap' dubbo-common/src/main/java/org/apache/dubbo/common/json/GenericJSONConverter.java
c 'Signature_METHODS_CACHE|primitiveDefaults' dubbo-common/src/main/java/org/apache/dubbo/common/utils/ReflectUtils.java
c loader dubbo-common/src/main/java/org/apache/dubbo/rpc/model/ApplicationModel.java
c protocol dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java
c loader dubbo-container/dubbo-container-api/src/main/java/org/apache/dubbo/container/Main.java
c 'ONE_DAY_IN_MIll|FOUR_HOURS_IN_MIll' dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/report/support/AbstractMetadataReport.java
c 'list|STRING_LIST_TYPE' dubbo-metadata/dubbo-metadata-definition-protobuf/src/main/java/org/apache/dubbo/metadata/definition/protobuf/ProtobufTypeBuilder.java
c executor dubbo-monitor/dubbo-monitor-api/src/main/java/org/apache/dubbo/monitor/support/AbstractMonitorFactory.java
c handlers dubbo-remoting/dubbo-remoting-http/src/main/java/org/apache/dubbo/remoting/http/servlet/DispatcherServlet.java
c eventLoopGroup dubbo-remoting/dubbo-remoting-netty4/src/main/java/org/apache/dubbo/remoting/transport/netty4/NettyClient.java
c logged dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/DeprecatedFilter.java
c protocol dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/CallbackServiceCodec.java
c tracers dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/filter/TraceFilter.java
c serverMap dubbo-rpc/dubbo-rpc-native-thrift/src/main/java/org/apache/dubbo/rpc/protocol/nativethrift/ThriftProtocol.java
c factory dubbo-serialization/dubbo-serialization-fst/src/main/java/org/apache/dubbo/common/serialize/fst/FstFactory.java
echo EXTERNAL
grep -rnwE 'exportedServiceURLs|subscribedServiceURLs|serviceDefinitions|DubboLogo|prompt' --include=*.java --include=*.xml --include=*.properties .
echo REFLECT
grep -rnE '"(engines|watchService|basedPoolingWatchService|modifiers|delay|watchEventsLoopThreadPool|Global(En|De)coderMap|Signature_METHODS_CACHE|loader|protocol|ONE_DAY_IN_MIll|FOUR_HOURS_IN_MIll|list|executor|handlers|eventLoopGroup|logged|tracers|serverMap|factory|prompt|dubbo|exportedServiceURLs)"' --include=*.java . | grep -iE 'field|reflect'
~~~

**Result 3**

~~~
exit code 0, 1.6s
== dubbo-cluster/src/main/java/org/apache/dubbo/rpc/cluster/router/script/ScriptRouter.java
57:    private static final Map<String, ScriptEngine> engines = new ConcurrentHashMap<>();
99:        return engines.computeIfAbsent(type, t -> {
== dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java
120:    private static final Optional<WatchService> watchService;
127:    private static final boolean basedPoolingWatchService;
129:    private static final WatchEvent.Modifier[] modifiers;
132:     * the delay to action in seconds. If null, execute indirectly
134:    private static final Integer delay;
142:    private static final ThreadPoolExecutor watchEventsLoopThreadPool;
146:        watchService = newWatchService();
147:        basedPoolingWatchService = detectPoolingBasedWatchService(watchService);
148:        modifiers = initWatchEventModifiers();
149:        delay = initDelay(modifiers);
150:        watchEventsLoopThreadPool = newWatchEventsLoopThreadPool();
217:            if (listeners.isEmpty()) { // If no element, it indicates watchService was registered before
224:                        configDirectory.toPath().register(watchService.get(), INTEREST_PATH_KINDS, modifiers);
252:        watchService.ifPresent(watchService -> {
257:                    processWatchEvents(watchService);
276:     * @param watchService {@link WatchService}
278:    private void processWatchEvents(WatchService watchService) {
283:                    watchKey = watchService.take();
364:        return delay(key, group, configFile -> {
383:        return delay(key, group, configFile -> {
402:    protected <V> V delay(String key, String group, ThrowableFunction<File, V> function) {
409:                    Integer delay = getDelay();
410:                    if (delay != null) {
411:                        // wait for delay in seconds
412:                        long timeout = SECONDS.toMillis(delay);
414:                            logger.debug(format("The config[key : %s, group : %s] is about to delay in %d ms.",
488:        return delay;
500:        return basedPoolingWatchService;
504:        return watchEventsLoopThreadPool;
529:    private static Integer initDelay(WatchEvent.Modifier[] modifiers) {
530:        return Stream.of(modifiers)
553:     * @param watchService the instance of {@link WatchService}
556:    private static boolean detectPoolingBasedWatchService(Optional<WatchService> watchService) {
557:        String className = watchService.map(Object::getClass).map(Class::getName).orElse(null);
562:        Optional<WatchService> watchService = null;
565:            watchService = Optional.of(fileSystem.newWatchService());
570:            watchService = Optional.empty();
572:        return watchService;
== dubbo-common/src/main/java/org/apache/dubbo/common/json/GenericJSONConverter.java
39:    private static final Map<Class<?>, Encoder> GlobalEncoderMap = new HashMap<Class<?>, Encoder>();
40:    private static final Map<Class<?>, Decoder> GlobalDecoderMap = new HashMap<Class<?>, Decoder>();
50:        GlobalEncoderMap.put(boolean.class, e);
51:        GlobalEncoderMap.put(Boolean.class, e);
59:        GlobalEncoderMap.put(int.class, e);
60:        GlobalEncoderMap.put(Integer.class, e);
61:        GlobalEncoderMap.put(short.class, e);
62:        GlobalEncoderMap.put(Short.class, e);
63:        GlobalEncoderMap.put(byte.class, e);
64:        GlobalEncoderMap.put(Byte.class, e);
65:        GlobalEncoderMap.put(AtomicInteger.class, e);
73:        GlobalEncoderMap.put(char.class, e);
74:        GlobalEncoderMap.put(Character.class, e);
82:        GlobalEncoderMap.put(long.class, e);
83:        GlobalEncoderMap.put(Long.class, e);
84:        GlobalEncoderMap.put(AtomicLong.class, e);
85:        GlobalEncoderMap.put(BigInteger.class, e);
93:        GlobalEncoderMap.put(float.class, e);
94:        GlobalEncoderMap.put(Float.class, e);
102:        GlobalEncoderMap.put(double.class, e);
103:        GlobalEncoderMap.put(Double.class, e);
104:        GlobalEncoderMap.put(BigDecimal.class, e);
112:        GlobalEncoderMap.put(String.class, e);
113:        GlobalEncoderMap.put(StringBuilder.class, e);
114:        GlobalEncoderMap.put(StringBuffer.class, e);
122:        GlobalEncoderMap.put(byte[].class, e);
130:        GlobalEncoderMap.put(Date.class, e);
134:        GlobalDecoderMap.put(String.class, d);
145:        GlobalDecoderMap.put(boolean.class, d);
156:        GlobalDecoderMap.put(Boolean.class, d);
167:        GlobalDecoderMap.put(char.class, d);
178:        GlobalDecoderMap.put(Character.class, d);
189:        GlobalDecoderMap.put(int.class, d);
200:        GlobalDecoderMap.put(Integer.class, d);
211:        GlobalDecoderMap.put(short.class, d);
222:        GlobalDecoderMap.put(Short.class, d);
233:        GlobalDecoderMap.put(long.class, d);
244:        GlobalDecoderMap.put(Long.class, d);
255:        GlobalDecoderMap.put(float.class, d);
266:        GlobalDecoderMap.put(Float.class, d);
277:        GlobalDecoderMap.put(double.class, d);
288:        GlobalDecoderMap.put(Double.class, d);
299:        GlobalDecoderMap.put(byte.class, d);
310:        GlobalDecoderMap.put(Byte.class, d);
321:        GlobalDecoderMap.put(byte[].class, d);
329:        GlobalDecoderMap.put(StringBuilder.class, d);
337:        GlobalDecoderMap.put(StringBuffer.class, d);
348:        GlobalDecoderMap.put(BigInteger.class, d);
359:        GlobalDecoderMap.put(BigDecimal.class, d);
370:        GlobalDecoderMap.put(AtomicInteger.class, d);
381:        GlobalDecoderMap.put(AtomicLong.class, d);
399:        GlobalDecoderMap.put(Date.class, d);
417:        GlobalDecoderMap.put(Locale.class, d);
428:        Encoder encoder = GlobalEncoderMap.get(c);
511:        Decoder decoder = GlobalDecoderMap.get(c);
== dubbo-common/src/main/java/org/apache/dubbo/common/utils/ReflectUtils.java
137:    private static final ConcurrentMap<String, Method> Signature_METHODS_CACHE = new ConcurrentH
...[11149791 characters omitted]...
HOD" missed="1" covered="0"/></method><counter type="INSTRUCTION" missed="75" covered="0"/><counter type="LINE" missed="28" covered="0"/><counter type="COMPLEXITY" missed="13" covered="0"/><counter type="METHOD" missed="13" covered="0"/><counter type="CLASS" missed="1" covered="0"/></class><class name="org/apache/dubbo/common/serialize/hessian2/Hessian2ObjectInput" sourcefilename="Hessian2ObjectInput.java"><method name="&lt;init&gt;" desc="(Ljava/io/InputStream;)V" line="33"><counter type="INSTRUCTION" missed="13" covered="0"/><counter type="LINE" missed="4" covered="0"/><counter type="COMPLEXITY" missed="1" covered="0"/><counter type="METHOD" missed="1" covered="0"/></method><method name="readBool" desc="()Z" line="40"><counter type="INSTRUCTION" missed="4" covered="0"/><counter type="LINE" missed="1" covered="0"/><counter type="COMPLEXITY" missed="1" covered="0"/><counter type="METHOD" missed="1" covered="0"/></method><method name="readByte" desc="()B" line="45"><counter type="INSTRUCTION" missed="5" covered="0"/><counter type="LINE" missed="1" covered="0"/><counter type="COMPLEXITY" missed="1" covered="0"/><counter type="METHOD" missed="1" covered="0"/></method><method name="readShort" desc="()S" line="50"><counter type="INSTRUCTION" missed="5" covered="0"/><counter type="LINE" missed="1" covered="0"/><counter type="COMPLEXITY" missed="1" covered="0"/><counter type="METHOD" missed="1" covered="0"/></method><method name="readInt" desc="()I" line="55"><counter type="INSTRUCTION" missed="4" covered="0"/><counter type="LINE" missed="1" covered="0"/><counter type="COMPLEXITY" missed="1" covered="0"/><counter type="METHOD" missed="1" covered="0"/></method><method name="readLong" desc="()J" line="60"><counter type="INSTRUCTION" missed="4" covered="0"/><counter type="LINE" missed="1" covered="0"/><counter type="COMPLEXITY" missed="1" covered="0"/><counter type="METHOD" missed="1" covered="0"/></method><method name="readFloat" desc="()F" line="65"><counter type="INSTRUCTION" missed="5" covered="0"/><counter type="LINE" missed="1" covered="0"/><counter type="COMPLEXITY" missed="1" covered="0"/><counter type="METHOD" missed="1" covered="0"/></method><method name="readDouble" desc="()D" line="70"><counter type="INSTRUCTION" missed="4" covered="0"/><counter type="LINE" missed="1" covered="0"/><counter type="COMPLEXITY" missed="1" covered="0"/><counter type="METHOD" missed="1" covered="0"/></method><method name="readBytes" desc="()[B" line="75"><counter type="INSTRUCTION" missed="4" covered="0"/><counter type="LINE" missed="1" covered="0"/><counter type="COMPLEXITY" missed="1" covered="0"/><counter type="METHOD" missed="1" covered="0"/></method><method name="readUTF" desc="()Ljava/lang/String;" line="80"><counter type="INSTRUCTION" missed="4" covered="0"/><counter type="LINE" missed="1" covered="0"/><counter type="COMPLEXITY" missed="1" covered="0"/><counter type="METHOD" missed="1" covered="0"/></method><method name="readObject" desc="()Ljava/lang/Object;" line="85"><counter type="INSTRUCTION" missed="4" covered="0"/><counter type="LINE" missed="1" covered="0"/><counter type="COMPLEXITY" missed="1" covered="0"/><counter type="METHOD" missed="1" covered="0"/></method><method name="readObject" desc="(Ljava/lang/Class;)Ljava/lang/Object;" line="92"><counter type="INSTRUCTION" missed="5" covered="0"/><counter type="LINE" missed="1" covered="0"/><counter type="COMPLEXITY" missed="1" covered="0"/><counter type="METHOD" missed="1" covered="0"/></method><method name="readObject" desc="(Ljava/lang/Class;Ljava/lang/reflect/Type;)Ljava/lang/Object;" line="97"><counter type="INSTRUCTION" missed="4" covered="0"/><counter type="LINE" missed="1" covered="0"/><counter type="COMPLEXITY" missed="1" covered="0"/><counter type="METHOD" missed="1" covered="0"/></method><counter type="INSTRUCTION" missed="65" covered="0"/><counter type="LINE" missed="16" covered="0"/><counter type="COMPLEXITY" missed="13" covered="0"/><counter type="METHOD" missed="13" covered="0"/><counter type="CLASS" missed="1" covered="0"/></class><sourcefile name="Hessian2ObjectOutput.java"><line nr="32" mi="2" ci="0" mb="0" cb="0"/><line nr="33" mi="6" ci="0" mb="0" cb="0"/><line nr="34" mi="4" ci="0" mb="0" cb="0"/><line nr="35" mi="1" ci="0" mb="0" cb="0"/><line nr="39" mi="4" ci="0" mb="0" cb="0"/><line nr="40" mi="1" ci="0" mb="0" cb="0"/><line nr="44" mi="4" ci="0" mb="0" cb="0"/><line nr="45" mi="1" ci="0" mb="0" cb="0"/><line nr="49" mi="4" ci="0" mb="0" cb="0"/><line nr="50" mi="1" ci="0" mb="0" cb="0"/><line nr="54" mi="4" ci="0" mb="0" cb="0"/><line nr="55" mi="1" ci="0" mb="0" cb="0"/><line nr="59" mi="4" ci="0" mb="0" cb="0"/><line nr="60" mi="1" ci="0" mb="0" cb="0"/><line nr="64" mi="5" ci="0" mb="0" cb="0"/><line nr="65" mi="1" ci="0" mb="0" cb="0"/><line nr="69" mi="4" ci="0" mb="0" cb="0"/><line nr="70" mi="1" ci="0" mb="0" cb="0"/><line nr="74" mi="4" ci="0" mb="0" cb="0"/><line nr="75" mi="1" ci="0" mb="0" cb="0"/><line nr="79" mi="6" ci="0" mb="0" cb="0"/><line nr="80" mi="1" ci="0" mb="0" cb="0"/><line nr="84" mi="4" ci="0" mb="0" cb="0"/><line nr="85" mi="1" ci="0" mb="0" cb="0"/><line nr="89" mi="4" ci="0" mb="0" cb="0"/><line nr="90" mi="1" ci="0" mb="0" cb="0"/><line nr="94" mi="3" ci="0" mb="0" cb="0"/><line nr="95" mi="1" ci="0" mb="0" cb="0"/><counter type="INSTRUCTION" missed="75" covered="0"/><counter type="LINE" missed="28" covered="0"/><counter type="COMPLEXITY" missed="13" covered="0"/><counter type="METHOD" missed="13" covered="0"/><counter type="CLASS" missed="1" covered="0"/></sourcefile><sourcefile name="Hessian2SerializerFactory.java"><line nr="23" mi="5" ci="0" mb="0" cb="0"/><line nr="30" mi="3" ci="0" mb="0" cb="0"/><counter type="INSTRUCTION" missed="8" covered="0"/><counter type="LINE" missed="2" covered="0"/><counter type="COMPLEXITY" missed="2" covered="0"/><counter type="METHOD" missed="2" covered="0"/><counter type="CLASS" missed="1" covered="0"/></sourcefile><sourcefile name="Hessian2Serialization.java"><line nr="37" mi="3" ci="0" mb="0" cb="0"/><line nr="41" mi="2" ci="0" mb="0" cb="0"/><line nr="46" mi="2" ci="0" mb="0" cb="0"/><line nr="51" mi="5" ci="0" mb="0" cb="0"/><line nr="56" mi="5" ci="0" mb="0" cb="0"/><counter type="INSTRUCTION" missed="17" covered="0"/><counter type="LINE" missed="5" covered="0"/><counter type="COMPLEXITY" missed="5" covered="0"/><counter type="METHOD" missed="5" covered="0"/><counter type="CLASS" missed="1" covered="0"/></sourcefile><sourcefile name="Hessian2ObjectInput.java"><line nr="33" mi="2" ci="0" mb="0" cb="0"/><line nr="34" mi="6" ci="0" mb="0" cb="0"/><line nr="35" mi="4" ci="0" mb="0" cb="0"/><line nr="36" mi="1" ci="0" mb="0" cb="0"/><line nr="40" mi="4" ci="0" mb="0" cb="0"/><line nr="45" mi="5" ci="0" mb="0" cb="0"/><line nr="50" mi="5" ci="0" mb="0" cb="0"/><line nr="55" mi="4" ci="0" mb="0" cb="0"/><line nr="60" mi="4" ci="0" mb="0" cb="0"/><line nr="65" mi="5" ci="0" mb="0" cb="0"/><line nr="70" mi="4" ci="0" mb="0" cb="0"/><line nr="75" mi="4" ci="0" mb="0" cb="0"/><line nr="80" mi="4" ci="0" mb="0" cb="0"/><line nr="85" mi="4" ci="0" mb="0" cb="0"/><line nr="92" mi="5" ci="0" mb="0" cb="0"/><line nr="97" mi="4" ci="0" mb="0" cb="0"/><counter type="INSTRUCTION" missed="65" covered="0"/><counter type="LINE" missed="16" covered="0"/><counter type="COMPLEXITY" missed="13" covered="0"/><counter type="METHOD" missed="13" covered="0"/><counter type="CLASS" missed="1" covered="0"/></sourcefile><counter type="INSTRUCTION" missed="165" covered="0"/><counter type="LINE" missed="51" covered="0"/><counter type="COMPLEXITY" missed="33" covered="0"/><counter type="METHOD" missed="33" covered="0"/><counter type="CLASS" missed="4" covered="0"/></package><counter type="INSTRUCTION" missed="165" covered="0"/><counter type="LINE" missed="51" covered="0"/><counter type="COMPLEXITY" missed="33" covered="0"/><counter type="METHOD" missed="33" covered="0"/><counter type="CLASS" missed="4" covered="0"/></group><counter type="INSTRUCTION" missed="87594" covered="0"/><counter type="BRANCH" missed="8939" covered="0"/><counter type="LINE" missed="19000" covered="0"/><counter type="COMPLEXITY" missed="9050" covered="0"/><counter type="METHOD" missed="4498" covered="0"/><counter type="CLASS" missed="393" covered="0"/></report>
./dubbo-common/src/main/java/org/apache/dubbo/config/ProviderConfig.java:138:     * Command line prompt
./dubbo-common/src/main/java/org/apache/dubbo/config/ProviderConfig.java:140:    private String prompt;
./dubbo-common/src/main/java/org/apache/dubbo/config/ProviderConfig.java:317:        return prompt;
./dubbo-common/src/main/java/org/apache/dubbo/config/ProviderConfig.java:320:    public void setPrompt(String prompt) {
./dubbo-common/src/main/java/org/apache/dubbo/config/ProviderConfig.java:321:        this.prompt = prompt;
./dubbo-common/src/main/java/org/apache/dubbo/config/ProtocolConfig.java:163:     * Command line prompt
./dubbo-common/src/main/java/org/apache/dubbo/config/ProtocolConfig.java:165:    private String prompt;
./dubbo-common/src/main/java/org/apache/dubbo/config/ProtocolConfig.java:401:        return prompt;
./dubbo-common/src/main/java/org/apache/dubbo/config/ProtocolConfig.java:404:    public void setPrompt(String prompt) {
./dubbo-common/src/main/java/org/apache/dubbo/config/ProtocolConfig.java:405:        this.prompt = prompt;
REFLECT
./dubbo-remoting/dubbo-remoting-api/src/test/java/org/apache/dubbo/remoting/handler/ConnectChannelHandlerTest.java:116:            executor = (ThreadPoolExecutor) getField(handler, "executor", 1);
./dubbo-remoting/dubbo-remoting-api/src/test/java/org/apache/dubbo/remoting/handler/ConnectChannelHandlerTest.java:132:        executor = (ThreadPoolExecutor) getField(handler, "executor", 1);
./dubbo-metadata/dubbo-metadata-definition-protobuf/src/main/java/org/apache/dubbo/metadata/definition/protobuf/ProtobufTypeBuilder.java:52:            STRING_LIST_TYPE = ProtobufTypeBuilder.class.getDeclaredField("list").getGenericType();

~~~

#### 4. bash

~~~
sed -n 75,330p dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java; echo =======; sed -n 36,110p dubbo-metadata/dubbo-metadata-definition-protobuf/src/main/java/org/apache/dubbo/metadata/definition/protobuf/ProtobufTypeBuilder.java; echo ====; cat dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/server/handler/TelnetProcessHandlerTest.java; sed -n 30,130p dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/QosProcessHandler.java; sed -n 17,40p dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/DubboLogo.java
~~~

**Result 4**

~~~
exit code 0, 0.3s
 *
 * @since 2.7.5
 */
public class FileSystemDynamicConfiguration extends AbstractDynamicConfiguration {

    public static final String CONFIG_CENTER_DIR_PARAM_NAME = PARAM_NAME_PREFIX + "dir";

    public static final String CONFIG_CENTER_ENCODING_PARAM_NAME = PARAM_NAME_PREFIX + "encoding";

    public static final String DEFAULT_CONFIG_CENTER_DIR_PATH = System.getProperty("user.home") + File.separator
            + ".dubbo" + File.separator + "config-center";

    public static final int DEFAULT_THREAD_POOL_SIZE = 1;

    public static final String DEFAULT_CONFIG_CENTER_ENCODING = "UTF-8";

    private static final WatchEvent.Kind[] INTEREST_PATH_KINDS = of(ENTRY_CREATE, ENTRY_DELETE, ENTRY_MODIFY);

    /**
     * The class name of {@linkplain sun.nio.fs.PollingWatchService}
     */
    private static final String POLLING_WATCH_SERVICE_CLASS_NAME = "sun.nio.fs.PollingWatchService";

    private static final int THREAD_POOL_SIZE = 1;

    /**
     * Logger
     */
    private static final Log logger = LogFactory.getLog(FileSystemDynamicConfiguration.class);


    /**
     * The unmodifiable map for {@link ConfigChangeType} whose key is the {@link WatchEvent.Kind#name() name} of
     * {@link WatchEvent.Kind WatchEvent's Kind}
     */
    private static final Map<String, ConfigChangeType> CONFIG_CHANGE_TYPES_MAP =
            unmodifiableMap(new HashMap<String, ConfigChangeType>() {
                // Initializes the elements that is mapping ConfigChangeType
                {
                    put(ENTRY_CREATE.name(), ConfigChangeType.ADDED);
                    put(ENTRY_DELETE.name(), ConfigChangeType.DELETED);
                    put(ENTRY_MODIFY.name(), ConfigChangeType.MODIFIED);
                }
            });

    private static final Optional<WatchService> watchService;

    /**
     * Is Pooling Based Watch Service
     *
     * @see #detectPoolingBasedWatchService(Optional)
     */
    private static final boolean basedPoolingWatchService;

    private static final WatchEvent.Modifier[] modifiers;

    /**
     * the delay to action in seconds. If null, execute indirectly
     */
    private static final Integer delay;

    /**
     * The thread pool for {@link WatchEvent WatchEvents} loop
     * It's optional if there is not any {@link ConfigurationListener} registration
     *
     * @see ThreadPoolExecutor
     */
    private static final ThreadPoolExecutor watchEventsLoopThreadPool;

    // static initialization
    static {
        watchService = newWatchService();
        basedPoolingWatchService = detectPoolingBasedWatchService(watchService);
        modifiers = initWatchEventModifiers();
        delay = initDelay(modifiers);
        watchEventsLoopThreadPool = newWatchEventsLoopThreadPool();
    }

    /**
     * The Root Directory for config center
     */
    private final File rootDirectory;

    private final String encoding;

    /**
     * The {@link Set} of {@link #groupDirectory(String) directories} that may be processing,
     * <p>
     * if {@link #isBasedPoolingWatchService()} is <code>false</code>, this properties will be
     * {@link Collections#emptySet() empty}
     *
     * @see #initProcessingDirectories()
     */
    private final Set<File> processingDirectories;

    private final Map<File, List<ConfigurationListener>> listenersRepository;

    public FileSystemDynamicConfiguration() {
        this(new File(DEFAULT_CONFIG_CENTER_DIR_PATH));
    }

    public FileSystemDynamicConfiguration(File rootDirectory) {
        this(rootDirectory, DEFAULT_CONFIG_CENTER_ENCODING);
    }

    public FileSystemDynamicConfiguration(File rootDirectory, String encoding) {
        this(rootDirectory, encoding, DEFAULT_THREAD_POOL_PREFIX);
    }

    public FileSystemDynamicConfiguration(File rootDirectory, String encoding, String threadPoolPrefixName) {
        this(rootDirectory, encoding, threadPoolPrefixName, DEFAULT_THREAD_POOL_SIZE);
    }

    public FileSystemDynamicConfiguration(File rootDirectory, String encoding, String threadPoolPrefixName,
                                          int threadPoolSize) {
        this(rootDirectory, encoding, threadPoolPrefixName, threadPoolSize, DEFAULT_THREAD_POOL_KEEP_ALIVE_TIME);
    }

    public FileSystemDynamicConfiguration(File rootDirectory, String encoding,
                                          String threadPoolPrefixName,
                                          int threadPoolSize,
                                          long keepAliveTime) {
        super(threadPoolPrefixName, threadPoolSize, keepAliveTime);
        this.rootDirectory = rootDirectory;
        this.encoding = encoding;
        this.processingDirectories = initProcessingDirectories();
        this.listenersRepository = new LinkedHashMap<>();
    }

    public FileSystemDynamicConfiguration(URL url) {
        this(initDirectory(url), getEncoding(url), getThreadPoolPrefixName(url), getThreadPoolSize(url),
                getThreadPoolKeepAliveTime(url));
    }

    private Set<File> initProcessingDirectories() {
        return isBasedPoolingWatchService() ? new LinkedHashSet<>() : emptySet();
    }

    @Override
    public void addListener(String key, String group, ConfigurationListener listener) {
        doInListener(key, group, (configFilePath, listeners) -> {

            if (listeners.isEmpty()) { // If no element, it indicates watchService was registered before
                ThrowableConsumer.execute(configFilePath, configFile -> {
                    FileUtils.forceMkdirParent(configFile);
                    // A rootDirectory to be watched
                    File configDirectory = configFile.getParentFile();
                    if (configDirectory != null) {
                        // Register the configDirectory
                        configDirectory.toPath().register(watchService.get(), INTEREST_PATH_KINDS, modifiers);
                    }
                });
            }

            // Add into cache
            l
...[3845 characters omitted]...
     }
    }

    private void removeProcessingDirectory(File configDirectory) {
        processingDirectories.remove(configDirectory);
    }

    private void notifyProcessingDirectory(File configDirectory) {
 =======
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class ProtobufTypeBuilder implements TypeBuilder {
    private final Logger logger = LoggerFactory.getLogger(getClass());
    private static final Pattern MAP_PATTERN = Pattern.compile("^java\\.util\\.Map<(\\S+), (\\S+)>$");
    private static final Pattern LIST_PATTERN = Pattern.compile("^java\\.util\\.List<(\\S+)>$");
    private static final List<String> list = null;
    /**
     * provide a List<String> type for TypeDefinitionBuilder.build(type,class,cache)
     * "repeated string" transform to ProtocolStringList, should be build as List<String> type.
     */
    private static Type STRING_LIST_TYPE;

    static {
        try {
            STRING_LIST_TYPE = ProtobufTypeBuilder.class.getDeclaredField("list").getGenericType();
        } catch (NoSuchFieldException e) {
            // do nothing
        }
    }

    @Override
    public boolean accept(Type type, Class<?> clazz) {
        if (clazz == null) {
            return false;
        }

        return GeneratedMessageV3.class.isAssignableFrom(clazz);
    }

    @Override
    public TypeDefinition build(Type type, Class<?> clazz, Map<Class<?>, TypeDefinition> typeCache) {
        TypeDefinition typeDefinition = new TypeDefinition(clazz.getName());
        try {
            GeneratedMessageV3.Builder builder = getMessageBuilder(clazz);
            typeDefinition = buildProtobufTypeDefinition(clazz, builder, typeCache);
        } catch (Exception e) {
            logger.info("TypeDefinition build failed.", e);
        }

        return typeDefinition;
    }

    private GeneratedMessageV3.Builder getMessageBuilder(Class<?> requestType) throws Exception {
        Method method = requestType.getMethod("newBuilder");
        return (GeneratedMessageV3.Builder) method.invoke(null, null);
    }

    private TypeDefinition buildProtobufTypeDefinition(Class<?> clazz, GeneratedMessageV3.Builder builder, Map<Class<?>, TypeDefinition> typeCache) {
        TypeDefinition typeDefinition = new TypeDefinition(clazz.getName());
        if (builder == null) {
            return typeDefinition;
        }

        Map<String, TypeDefinition> properties = new HashMap<>();
        Method[] methods = builder.getClass().getDeclaredMethods();
        for (Method method : methods) {
            String methodName = method.getName();

            if (isSimplePropertySettingMethod(method)) {
                // property of custom type or primitive type
                properties.put(generateSimpleFiledName(methodName), TypeDefinitionBuilder.build(method.getGenericParameterTypes()[0], method.getParameterTypes()[0], typeCache));
            } else if (isMapPropertySettingMethod(method)) {
                // property of map
                Type type = method.getGenericParameterTypes()[0];
                String fieldName = generateMapFieldName(methodName);
                validateMapType(fieldName, type.toString());
                properties.put(fieldName, TypeDefinitionBuilder.build(type, method.getParameterTypes()[0], typeCache));
            } else if (isListPropertyGettingMethod(method)) {
                // property of list
                Type type = method.getGenericReturnType();
                String fieldName = generateListFieldName(methodName);
                TypeDefinition td;
                if (ProtocolStringList.class.isAssignableFrom(method.getReturnType())) {
====
/*
 * Licensed to the Apache Software Foundation (ASF) under one or more
 * contributor license agreements.  See the NOTICE file distributed with
 * this work for additional information regarding copyright ownership.
 * The ASF licenses this file to You under the Apache License, Version 2.0
 * (the "License"); you may not use this file except in compliance with
 * the License.  You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
package org.apache.dubbo.qos.server.handler;

import io.netty.channel.ChannelFuture;
import io.netty.channel.ChannelFutureListener;
import io.netty.channel.ChannelHandlerContext;
import org.junit.jupiter.api.Test;
import org.mockito.ArgumentCaptor;
import org.mockito.Mockito;

import static org.hamcrest.Matchers.contains;
import static org.hamcrest.Matchers.containsString;
import static org.hamcrest.MatcherAssert.assertThat;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

public class TelnetProcessHandlerTest {
    @Test
    public void testPrompt() throws Exception {
        ChannelHandlerContext context = mock(ChannelHandlerContext.class);
        TelnetProcessHandler handler = new TelnetProcessHandler();
        handler.channelRead0(context, "");
        verify(context).writeAndFlush(QosProcessHandler.prompt);
    }

    @Test
    public void testBye() throws Exception {
        ChannelHandlerContext context = mock(ChannelHandlerContext.class);
        TelnetProcessHandler handler = new TelnetProcessHandler();
        ChannelFuture future = mock(ChannelFuture.class);
        when(context.writeAndFlush("BYE!\n")).thenReturn(future);
        handler.channelRead0(context, "quit");
        verify(future).addListener(ChannelFutureListener.CLOSE);
    }

    @Test
    public void testUnknownCommand() throws Exception {
        ChannelHandlerContext context = mock(ChannelHandlerContext.class);
        TelnetProcessHandler handler = new TelnetProcessHandler();
        handler.channelRead0(context, "unknown");
        ArgumentCaptor<String> captor = ArgumentCaptor.forClass(String.class);
        verify(context, Mockito.atLeastOnce()).writeAndFlush(captor.capture());
        assertThat(captor.getAllValues(), contains("unknown :no such command", "\r\ndubbo>"));
    }

    @Test
    public void testGreeting() throws Exception {
        ChannelHandlerContext context = mock(ChannelHandlerContext.class);
        TelnetProcessHandler handler = new TelnetProcessHandler();
        handler.channelRead0(context, "greeting");
        ArgumentCaptor<String> captor = ArgumentCaptor.forClass(String.class);
        verify(context).writeAndFlush(captor.capture());
        assertThat(captor.getValue(), containsString("greeting"));
        assertThat(captor.getValue(), containsString("dubbo>"));
    }
}
import io.netty.handler.timeout.IdleStateHandler;
import io.netty.util.CharsetUtil;
import io.netty.util.concurrent.ScheduledFuture;
import org.apache.dubbo.common.utils.ExecutorUtil;

import java.util.List;
import java.util.concurrent.TimeUnit;

public class QosProcessHandler extends ByteToMessageDecoder {

    private ScheduledFuture<?> welcomeFuture;

    private String welcome;
    // true means to accept foreign IP
    private boolean acceptForeignIp;

    public static final String prompt = "dubbo>";

    public QosProcessHandler(String welcome, boolean acceptForeignIp) {
        this.welcome = welcome;
        this.acceptForeignIp = acceptForeignIp;
    }

    @Override
    public void channelActive(final ChannelHandlerContext ctx) throws Exception {
        welcomeFuture = ctx.executor().schedule(new Runnable() {

            @Override
            public void run() {
                if (welcome != null) {
                    ctx.write(Unpooled.wrappedBuffer(welcome.getBytes()));
                    ctx.writeAndFlush(Unpooled.wrappedBuffer(prompt.getBytes()));
                }
            }

        }, 500, TimeUnit.MILLISECONDS);
    }

    @Override
    protected void decode(ChannelHandlerContext ctx, ByteBuf in, List<Object> out) throws Exception {
        if (in.readableBytes() < 1) {
            return;
        }

        // read one byte to guess protocol
        final int magic = in.getByte(in.readerIndex());

        ChannelPipeline p = ctx.pipeline();
        p.addLast(new LocalHostPermitHandler(acceptForeignIp));
        if (isHttp(magic)) {
            // no welcome output for http protocol
            if (welcomeFuture != null && welcomeFuture.isCancellable()) {
                welcomeFuture.cancel(false);
            }
            p.addLast(new HttpServerCodec());
            p.addLast(new HttpObjectAggregator(1048576));
            p.addLast(new HttpProcessHandler());
            p.remove(this);
        } else {
            p.addLast(new LineBasedFrameDecoder(2048));
            p.addLast(new StringDecoder(CharsetUtil.UTF_8));
            p.addLast(new StringEncoder(CharsetUtil.UTF_8));
            p.addLast(new IdleStateHandler(0, 0, 5 * 60));
            p.addLast(new TelnetProcessHandler());
            p.remove(this);
        }
    }

    @Override
    public void userEventTriggered(ChannelHandlerContext ctx, Object evt) throws Exception {
        if (evt instanceof IdleStateEvent) {
            ExecutorUtil.cancelScheduledFuture(welcomeFuture);
            ctx.close();
        }
    }

    // G for GET, and P for POST
    private static boolean isHttp(int magic) {
        return magic == 'G' || magic == 'P';
    }
}
package org.apache.dubbo.qos.server;

public class DubboLogo {
    public static final String dubbo =
                    "   ___   __  __ ___   ___   ____     " + System.lineSeparator() +
                    "  / _ \\ / / / // _ ) / _ ) / __ \\  " + System.lineSeparator() +
                    " / // // /_/ // _  |/ _  |/ /_/ /    " + System.lineSeparator() +
                    "/____/ \\____//____//____/ \\____/   " + System.lineSeparator();
}

~~~

#### 5. bash

~~~
sed -n 36,80p dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/BaseWritableMetadataService.java; ls dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/server/handler; grep -rn "BaseWritableMetadataService" --include=*.java . | grep -v import; find . -name 'checkstyle*'
~~~

**Result 5**

~~~
exit code 0, 0.7s
    /**
     * All exported {@link URL urls} {@link Map} whose key is the return value of {@link URL#getServiceKey()} method
     * and value is the {@link SortedSet sorted set} of the {@link URL URLs}
     */
    static ConcurrentNavigableMap<String, SortedSet<URL>> exportedServiceURLs = new ConcurrentSkipListMap<>();

    // ==================================================================================== //

    // =================================== Subscription =================================== //

    /**
     * The subscribed {@link URL urls} {@link Map} of {@link MetadataService},
     * whose key is the return value of {@link URL#getServiceKey()} method and value is
     * the {@link SortedSet sorted set} of the {@link URL URLs}
     */
    final static ConcurrentNavigableMap<String, SortedSet<URL>> subscribedServiceURLs = new ConcurrentSkipListMap<>();

    final static ConcurrentNavigableMap<String, String> serviceDefinitions = new ConcurrentSkipListMap<>();


    boolean throwableAction(Consumer<URL> consumer, URL url) {
        try {
            consumer.accept(url);
        } catch (Exception e) {
            logger.error("Failed to remove url metadata to remote center, url is: " + url);
            return false;
        }
        return true;
    }

    public SortedSet<String> getSubscribedURLs() {
        return getAllUnmodifiableServiceURLs(subscribedServiceURLs);
    }

    static SortedSet<String> getAllUnmodifiableServiceURLs(Map<String, SortedSet<URL>> serviceURLs) {
        return MetadataService.toSortedStrings(serviceURLs.values().stream().flatMap(Collection::stream));
    }
}
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store:
InMemoryWritableMetadataServiceTest.java
InterfaceNameTestService.java
InterfaceNameTestService2.java
RemoteWritableMeatadataServiceTest.java
RemoteWritableMetadataServiceDelegateTest.java
RetryTestService.java

dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/server/handler:
HttpProcessHandlerTest.java
LocalHostPermitHandlerTest.java
QosProcessHandlerTest.java
TelnetProcessHandlerTest.java
./dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/BaseWritableMetadataService.java:31:public class BaseWritableMetadataService {
./codestyle/checkstyle-suppressions.xml
./codestyle/checkstyle.xml

~~~

#### 6. bash

~~~
c(){ echo "== $2"; grep -nwE "$1" $2; }
c 'Signature_METHODS_CACHE|primitiveDefaults' dubbo-common/src/main/java/org/apache/dubbo/common/utils/ReflectUtils.java
c loader dubbo-common/src/main/java/org/apache/dubbo/rpc/model/ApplicationModel.java
c protocol dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java
c loader dubbo-container/dubbo-container-api/src/main/java/org/apache/dubbo/container/Main.java
c 'ONE_DAY_IN_MIll|FOUR_HOURS_IN_MIll' dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/report/support/AbstractMetadataReport.java
c 'list|STRING_LIST_TYPE' dubbo-metadata/dubbo-metadata-definition-protobuf/src/main/java/org/apache/dubbo/metadata/definition/protobuf/ProtobufTypeBuilder.java
c executor dubbo-monitor/dubbo-monitor-api/src/main/java/org/apache/dubbo/monitor/support/AbstractMonitorFactory.java
c handlers dubbo-remoting/dubbo-remoting-http/src/main/java/org/apache/dubbo/remoting/http/servlet/DispatcherServlet.java
c eventLoopGroup dubbo-remoting/dubbo-remoting-netty4/src/main/java/org/apache/dubbo/remoting/transport/netty4/NettyClient.java
c logged dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/DeprecatedFilter.java
c protocol dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/CallbackServiceCodec.java
c tracers dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/filter/TraceFilter.java
c serverMap dubbo-rpc/dubbo-rpc-native-thrift/src/main/java/org/apache/dubbo/rpc/protocol/nativethrift/ThriftProtocol.java
c factory dubbo-serialization/dubbo-serialization-fst/src/main/java/org/apache/dubbo/common/serialize/fst/FstFactory.java
echo EXTERNAL
S=$(find . -type d -path '*/src' -not -path '*/target/*')
grep -rnwE 'exportedServiceURLs|subscribedServiceURLs|serviceDefinitions|DubboLogo|QosProcessHandler' --include=*.java $S | cut -c1-260
grep -nw prompt dubbo-plugin/dubbo-qos/src -r
echo OTHERS
grep -rnE '\bstatic\b' --include=*.java $S | grep /src/main/ | grep -w final | grep -E '^[^:]*:[0-9]+:\s+[a-zA-Z ]*static [^(=]*\s[A-Za-z0-9_]*[a-z][A-Za-z0-9_]*\s*(=|;)' | grep -vE 'serialVersionUID|\blogger\b|\blog\b'|cut -c1-260
~~~

**Result 6**

~~~
exit code 0, 1.0s
== dubbo-common/src/main/java/org/apache/dubbo/common/utils/ReflectUtils.java
137:    private static final ConcurrentMap<String, Method> Signature_METHODS_CACHE = new ConcurrentHashMap<String, Method>();
139:    private static Map<Class<?>, Object> primitiveDefaults = new HashMap<>();
142:        primitiveDefaults.put(int.class, 0);
143:        primitiveDefaults.put(long.class, 0L);
144:        primitiveDefaults.put(byte.class, (byte) 0);
145:        primitiveDefaults.put(char.class, (char) 0);
146:        primitiveDefaults.put(short.class, (short) 0);
147:        primitiveDefaults.put(float.class, (float) 0);
148:        primitiveDefaults.put(double.class, (double) 0);
149:        primitiveDefaults.put(boolean.class, false);
150:        primitiveDefaults.put(void.class, null);
914:        Method method = Signature_METHODS_CACHE.get(signature);
942:        Signature_METHODS_CACHE.put(signature, method);
1085:            return primitiveDefaults.get(m.getReturnType());
1093:            return primitiveDefaults.get(classType);
== dubbo-common/src/main/java/org/apache/dubbo/rpc/model/ApplicationModel.java
78:    private static final ExtensionLoader<FrameworkExt> loader = ExtensionLoader.getExtensionLoader(FrameworkExt.class);
88:        return (Environment) loader.getExtension(Environment.NAME);
92:        return (ConfigManager) loader.getExtension(ConfigManager.NAME);
96:        return (ServiceRepository) loader.getExtension(ServiceRepository.NAME);
== dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java
117:    private static final Protocol protocol = ExtensionLoader.getExtensionLoader(Protocol.class).getAdaptiveExtension();
219:        // if protocol is not injvm checkRegistry
457:                        //if protocol is only injvm ,not register
483:                        Exporter<?> exporter = protocol.export(wrapperInvoker);
493:                    Exporter<?> exporter = protocol.export(wrapperInvoker);
519:        Exporter<?> exporter = protocol.export(
613:     * Configuration priority: environment variable -> java system properties -> port property in protocol config file
614:     * -> protocol default port
686:    private Integer getRandomPort(String protocol) {
687:        protocol = protocol.toLowerCase();
688:        return RANDOM_PORT_MAP.getOrDefault(protocol, Integer.MIN_VALUE);
691:    private void putRandomPort(String protocol, Integer port) {
692:        protocol = protocol.toLowerCase();
693:        if (!RANDOM_PORT_MAP.containsKey(protocol)) {
694:            RANDOM_PORT_MAP.put(protocol, port);
695:            logger.warn("Use random available port(" + port + ") for protocol " + protocol);
== dubbo-container/dubbo-container-api/src/main/java/org/apache/dubbo/container/Main.java
48:    private static final ExtensionLoader<Container> loader = ExtensionLoader.getExtensionLoader(Container.class);
57:                String config = ConfigUtils.getProperty(CONTAINER_KEY, loader.getDefaultExtensionName());
63:                containers.add(loader.getExtension(args[i]));
== dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/report/support/AbstractMetadataReport.java
84:    private static final int ONE_DAY_IN_MIll = 60 * 24 * 60 * 1000;
85:    private static final int FOUR_HOURS_IN_MIll = 60 * 4 * 60 * 1000;
129:            scheduler.scheduleAtFixedRate(this::publishAll, calculateStartTime(), ONE_DAY_IN_MIll, TimeUnit.MILLISECONDS);
388:        long subtract = calendar.getTimeInMillis() + ONE_DAY_IN_MIll - nowMill;
389:        return subtract + (FOUR_HOURS_IN_MIll / 2) + ThreadLocalRandom.current().nextInt(FOUR_HOURS_IN_MIll);
== dubbo-metadata/dubbo-metadata-definition-protobuf/src/main/java/org/apache/dubbo/metadata/definition/protobuf/ProtobufTypeBuilder.java
43:    private static final List<String> list = null;
48:    private static Type STRING_LIST_TYPE;
52:            STRING_LIST_TYPE = ProtobufTypeBuilder.class.getDeclaredField("list").getGenericType();
106:                // property of list
113:                    td = TypeDefinitionBuilder.build(STRING_LIST_TYPE, List.class, typeCache);
168:     * get list property name from setting method.<br/>
== dubbo-monitor/dubbo-monitor-api/src/main/java/org/apache/dubbo/monitor/support/AbstractMonitorFactory.java
61:     * The monitor create executor
63:    private static final ExecutorService executor = new ThreadPoolExecutor(0, 10, 60L, TimeUnit.SECONDS, new SynchronousQueue<Runnable>(), new NamedThreadFactory("DubboMonitorCreator", true));
90:            completableFuture.thenRunAsync(new MonitorListener(key), executor);
== dubbo-remoting/dubbo-remoting-http/src/main/java/org/apache/dubbo/remoting/http/servlet/DispatcherServlet.java
35:    private static final Map<Integer, HttpHandler> handlers = new ConcurrentHashMap<Integer, HttpHandler>();
43:        handlers.put(port, processor);
47:        handlers.remove(port);
57:        HttpHandler handler = handlers.get(request.getLocalPort());
== dubbo-remoting/dubbo-remoting-netty4/src/main/java/org/apache/dubbo/remoting/transport/netty4/NettyClient.java
46:import static org.apache.dubbo.remoting.transport.netty4.NettyEventLoopFactory.eventLoopGroup;
58:    private static final EventLoopGroup eventLoopGroup = eventLoopGroup(Constants.DEFAULT_IO_THREADS, "NettyClientWorker");
94:        bootstrap.group(eventLoopGroup)
== dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/DeprecatedFilter.java
45:    private static final Set<String> logged = new ConcurrentHashSet<String>();
50:        if (!logged.contains(key)) {
51:            logged.add(key);
== dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/CallbackServiceCodec.java
17:package org.apache.dubbo.rpc.protocol.dubbo;
33:import org.apache.dubbo.rpc.protocol.AsyncToSyncInvoker;
47:import static org.apache.dubbo.rpc.protocol.dubbo.Constants.CALLBACK_SERVICE_KEY;
48:import static org.apache.dubbo.rpc.protocol.dubbo.Constants.
...[14537 characters omitted]...
ava/org/apache/dubbo/metadata/store/redis/RedisMetadataReport.java:80:    protected void doStoreProviderMetadata(MetadataIdentifier providerMetadataIdentifier, String serviceDefinitions) {
./dubbo-metadata/dubbo-metadata-report-redis/src/main/java/org/apache/dubbo/metadata/store/redis/RedisMetadataReport.java:81:        this.storeMetadata(providerMetadataIdentifier, serviceDefinitions);
./dubbo-metadata/dubbo-metadata-report-nacos/src/main/java/org/apache/dubbo/metadata/store/nacos/NacosMetadataReport.java:159:    protected void doStoreProviderMetadata(MetadataIdentifier providerMetadataIdentifier, String serviceDefinitions) {
./dubbo-metadata/dubbo-metadata-report-nacos/src/main/java/org/apache/dubbo/metadata/store/nacos/NacosMetadataReport.java:160:        this.storeMetadata(providerMetadataIdentifier, serviceDefinitions);
./dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/Server.java:22:import org.apache.dubbo.qos.server.handler.QosProcessHandler;
./dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/Server.java:63:        this.welcome = DubboLogo.dubbo;
./dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/Server.java:99:                ch.pipeline().addLast(new QosProcessHandler(welcome, acceptForeignIp));
./dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/TelnetProcessHandler.java:45:            ctx.writeAndFlush(QosProcessHandler.prompt);
./dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/TelnetProcessHandler.java:55:                    ctx.writeAndFlush(result + QosConstants.BR_STR + QosProcessHandler.prompt);
./dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/TelnetProcessHandler.java:59:                ctx.writeAndFlush(QosConstants.BR_STR + QosProcessHandler.prompt);
./dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/TelnetProcessHandler.java:63:                ctx.writeAndFlush(QosConstants.BR_STR + QosProcessHandler.prompt);
./dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/QosProcessHandler.java:38:public class QosProcessHandler extends ByteToMessageDecoder {
./dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/QosProcessHandler.java:48:    public QosProcessHandler(String welcome, boolean acceptForeignIp) {
./dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/DubboLogo.java:19:public class DubboLogo {
./dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/server/handler/TelnetProcessHandlerTest.java:39:        verify(context).writeAndFlush(QosProcessHandler.prompt);
./dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/server/handler/QosProcessHandlerTest.java:43:        QosProcessHandler handler = new QosProcessHandler("welcome", false);
./dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/server/handler/QosProcessHandlerTest.java:57:        QosProcessHandler handler = new QosProcessHandler("welcome", false);
dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/legacy/CountTelnetHandler.java:86:                final String prompt = channel.getUrl().getParameter("prompt", "telnet");
dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/legacy/CountTelnetHandler.java:105:                            channel.send("\r\n" + prompt + "> ");
dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/TelnetProcessHandler.java:45:            ctx.writeAndFlush(QosProcessHandler.prompt);
dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/TelnetProcessHandler.java:55:                    ctx.writeAndFlush(result + QosConstants.BR_STR + QosProcessHandler.prompt);
dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/TelnetProcessHandler.java:59:                ctx.writeAndFlush(QosConstants.BR_STR + QosProcessHandler.prompt);
dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/TelnetProcessHandler.java:63:                ctx.writeAndFlush(QosConstants.BR_STR + QosProcessHandler.prompt);
dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/QosProcessHandler.java:46:    public static final String prompt = "dubbo>";
dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/QosProcessHandler.java:61:                    ctx.writeAndFlush(Unpooled.wrappedBuffer(prompt.getBytes()));
dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/server/handler/TelnetProcessHandlerTest.java:39:        verify(context).writeAndFlush(QosProcessHandler.prompt);
OTHERS
./dubbo-remoting/dubbo-remoting-netty4/src/main/java/org/apache/dubbo/remoting/transport/netty4/NettyClient.java:58:    private static final EventLoopGroup eventLoopGroup = eventLoopGroup(Constants.DEFAULT_IO_THREADS, "NettyClientWorker");
./dubbo-remoting/dubbo-remoting-http/src/main/java/org/apache/dubbo/remoting/http/servlet/DispatcherServlet.java:35:    private static final Map<Integer, HttpHandler> handlers = new ConcurrentHashMap<Integer, HttpHandler>();
./dubbo-rpc/dubbo-rpc-native-thrift/src/main/java/org/apache/dubbo/rpc/protocol/nativethrift/ThriftProtocol.java:58:    private static final Map<String, TServer> serverMap = new HashMap<>();
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/DeprecatedFilter.java:45:    private static final Set<String> logged = new ConcurrentHashSet<String>();
./dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/CallbackServiceCodec.java:59:    private static final DubboProtocol protocol = DubboProtocol.getDubboProtocol();
./dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/filter/TraceFilter.java:54:    private static final ConcurrentMap<String, Set<Channel>> tracers = new ConcurrentHashMap<>();
./dubbo-registry/dubbo-registry-api/src/main/java/org/apache/dubbo/registry/support/AbstractRegistryFactory.java:56:    private static final AtomicBoolean destroyed = new AtomicBoolean(false);
./dubbo-serialization/dubbo-serialization-fst/src/main/java/org/apache/dubbo/common/serialize/fst/FstFactory.java:33:    private static final FstFactory factory = new FstFactory();
./dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java:117:    private static final Protocol protocol = ExtensionLoader.getExtensionLoader(Protocol.class).getAdaptiveExtension();
./dubbo-cluster/src/main/java/org/apache/dubbo/rpc/cluster/router/script/ScriptRouter.java:57:    private static final Map<String, ScriptEngine> engines = new ConcurrentHashMap<>();
./dubbo-container/dubbo-container-api/src/main/java/org/apache/dubbo/container/Main.java:48:    private static final ExtensionLoader<Container> loader = ExtensionLoader.getExtensionLoader(Container.class);
./dubbo-monitor/dubbo-monitor-api/src/main/java/org/apache/dubbo/monitor/support/AbstractMonitorFactory.java:63:    private static final ExecutorService executor = new ThreadPoolExecutor(0, 10, 60L, TimeUnit.SECONDS, new SynchronousQueue<Runnable>(), new Named
./dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/report/support/AbstractMetadataReport.java:84:    private static final int ONE_DAY_IN_MIll = 60 * 24 * 60 * 1000;
./dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/report/support/AbstractMetadataReport.java:85:    private static final int FOUR_HOURS_IN_MIll = 60 * 4 * 60 * 1000;
./dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/BaseWritableMetadataService.java:51:    final static ConcurrentNavigableMap<String, SortedSet<URL>> subscribedServiceURLs = new ConcurrentSkipListMap<>();
./dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/BaseWritableMetadataService.java:53:    final static ConcurrentNavigableMap<String, String> serviceDefinitions = new ConcurrentSkipListMap<>();
./dubbo-metadata/dubbo-metadata-definition-protobuf/src/main/java/org/apache/dubbo/metadata/definition/protobuf/ProtobufTypeBuilder.java:43:    private static final List<String> list = null;
./dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/QosProcessHandler.java:46:    public static final String prompt = "dubbo>";
./dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/DubboLogo.java:20:    public static final String dubbo =
./dubbo-common/src/main/java/org/apache/dubbo/common/utils/ReflectUtils.java:137:    private static final ConcurrentMap<String, Method> Signature_METHODS_CACHE = new ConcurrentHashMap<String, Method>();
./dubbo-common/src/main/java/org/apache/dubbo/common/json/GenericJSONConverter.java:39:    private static final Map<Class<?>, Encoder> GlobalEncoderMap = new HashMap<Class<?>, Encoder>();
./dubbo-common/src/main/java/org/apache/dubbo/common/json/GenericJSONConverter.java:40:    private static final Map<Class<?>, Decoder> GlobalDecoderMap = new HashMap<Class<?>, Decoder>();
./dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java:120:    private static final Optional<WatchService> watchService;
./dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java:127:    private static final boolean basedPoolingWatchService;
./dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java:129:    private static final WatchEvent.Modifier[] modifiers;
./dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java:134:    private static final Integer delay;
./dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java:142:    private static final ThreadPoolExecutor watchEventsLoopThreadPool;
./dubbo-common/src/main/java/org/apache/dubbo/rpc/model/ApplicationModel.java:78:    private static final ExtensionLoader<FrameworkExt> loader = ExtensionLoader.getExtensionLoader(FrameworkExt.class);

~~~

#### 7. bash

~~~
sed -n 395,425p dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java; sed -n 245,275p dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java;  sed -n 480,580p dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java; cat dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/server/handler/QosProcessHandlerTest.java | sed -n 17,200p; git log -3 --stat --format='%h %s' -- '*Test.java' | head -30; grep -rnE 'getDeclaredField\(' --include=*.java dubbo-*/ | grep -v target | head -40
~~~

**Result 7**

~~~
exit code 0, 0.4s
     *
     * @param key      the key to represent a configuration
     * @param group    the group where the key belongs to
     * @param function the customized {@link Function function} with {@link File}
     * @param <V>      the computed value
     * @return
     */
    protected <V> V delay(String key, String group, ThrowableFunction<File, V> function) {
        File configFile = configFile(key, group);
        // Must be based on PoolingWatchService and has listeners under config file
        if (isBasedPoolingWatchService()) {
            File configDirectory = configFile.getParentFile();
            executeMutually(configDirectory, () -> {
                if (hasListeners(configFile) && isProcessing(configDirectory)) {
                    Integer delay = getDelay();
                    if (delay != null) {
                        // wait for delay in seconds
                        long timeout = SECONDS.toMillis(delay);
                        if (logger.isDebugEnabled()) {
                            logger.debug(format("The config[key : %s, group : %s] is about to delay in %d ms.",
                                    key, group, timeout));
                        }
                        configDirectory.wait(timeout);
                    }
                }
                addProcessing(configDirectory);
                return null;
            });
        }

        V value = null;
    }

    public File configFile(String key, String group) {
        return new File(groupDirectory(group), key);
    }

    private void doInListener(String key, String group, BiConsumer<File, List<ConfigurationListener>> consumer) {
        watchService.ifPresent(watchService -> {
            File configFile = configFile(key, group);
            executeMutually(configFile.getParentFile(), () -> {
                // process the WatchEvents if not start
                if (!isProcessingWatchEvents()) {
                    processWatchEvents(watchService);
                }

                List<ConfigurationListener> listeners = getListeners(configFile);
                consumer.accept(configFile, listeners);

                // Nothing to return
                return null;
            });
        });
    }

    private static boolean isProcessingWatchEvents() {
        return getWatchEventsLoopThreadPool().getActiveCount() > 0;
    }

    /**
     * Process the {@link WatchEvent WatchEvents} loop in async execution
     *
        return rootDirectory;
    }

    public String getEncoding() {
        return encoding;
    }

    protected Integer getDelay() {
        return delay;
    }

    /**
     * It's whether the implementation of {@link WatchService} is based on {@linkplain sun.nio.fs.PollingWatchService}
     * or not.
     * <p>
     *
     * @return if based, return <code>true</code>, or <code>false</code>
     * @see #detectPoolingBasedWatchService(Optional)
     */
    protected static boolean isBasedPoolingWatchService() {
        return basedPoolingWatchService;
    }

    protected static ThreadPoolExecutor getWatchEventsLoopThreadPool() {
        return watchEventsLoopThreadPool;
    }

    protected ThreadPoolExecutor getWorkersThreadPool() {
        return super.getWorkersThreadPool();
    }

    private <V> V executeMutually(Object mutex, Callable<V> callable) {
        V value = null;
        synchronized (mutex) {
            try {
                value = callable.call();
            } catch (Exception e) {
                if (logger.isErrorEnabled()) {
                    logger.error(e.getMessage(), e);
                }
            }
        }
        return value;
    }

    private static <T> T[] of(T... values) {
        return values;
    }

    private static Integer initDelay(WatchEvent.Modifier[] modifiers) {
        return Stream.of(modifiers)
                .filter(modifier -> modifier instanceof SensitivityWatchEventModifier)
                .map(SensitivityWatchEventModifier.class::cast)
                .map(SensitivityWatchEventModifier::sensitivityValueInSeconds)
                .max(Integer::compareTo)
                .orElse(null);
    }

    private static WatchEvent.Modifier[] initWatchEventModifiers() {
        if (isBasedPoolingWatchService()) { // If based on PollingWatchService, High sensitivity will be used
            return of(SensitivityWatchEventModifier.HIGH);
        } else {
            return of();
        }
    }

    /**
     * Detect the argument of {@link WatchService} is based on {@linkplain sun.nio.fs.PollingWatchService}
     * or not.
     * <p>
     * Some platforms do not provide the native implementation of {@link WatchService}, just use
     * {@linkplain sun.nio.fs.PollingWatchService} in periodic poll file modifications.
     *
     * @param watchService the instance of {@link WatchService}
     * @return if based, return <code>true</code>, or <code>false</code>
     */
    private static boolean detectPoolingBasedWatchService(Optional<WatchService> watchService) {
        String className = watchService.map(Object::getClass).map(Class::getName).orElse(null);
        return POLLING_WATCH_SERVICE_CLASS_NAME.equals(className);
    }

    private static Optional<WatchService> newWatchService() {
        Optional<WatchService> watchService = null;
        FileSystem fileSystem = FileSystems.getDefault();
        try {
            watchService = Optional.of(fileSystem.newWatchService());
        } catch (IOException e) {
            if (logger.isErrorEnabled()) {
                logger.error(e.getMessage(), e);
            }
            watchService = Optional.empty();
        }
        return watchService;
    }

    protected static File initDirectory(URL url) {
        String directoryPath = getParameter(url, CONFIG_CENTER_DIR_PARAM_NAME, url == null ? null : url.getPath());
        File rootDirectory = null;
        if (!StringUtils.isBlank(directoryPath)) {
            rootDirectory = new File("/" + directoryPath);
        }
package org.apache.dubbo.qos.server.handler;

import io.netty.buffer.ByteBuf;
import io.netty.buffer.Unpooled;
import io.netty.channel.ChannelHandlerContext;
import io.netty.channel.ChannelPipeline;
import io.netty.handler.codec.LineBasedFrameDecoder;
import io.netty.handler.codec.http.HttpObjectAggregator;
import io.netty.handler.codec.http.HttpServerCodec;
import io.netty.handler.codec.string.StringDecoder;
import io.netty.handler.codec.string.StringEncoder;
import org.junit.jupiter.api.Test;
import org.mockito.Mockito;

import java.util.Collections;

import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.verify;

public class QosProcessHandlerTest {
    @Test
    public void testDecodeHttp() throws Exception {
        ByteBuf buf = Unpooled.wrappedBuffer(new byte[] {'G'});
        ChannelHandlerContext context = Mockito.mock(ChannelHandlerContext.class);
        ChannelPipeline pipeline = Mockito.mock(ChannelPipeline.class);
        Mockito.when(context.pipeline()).thenReturn(pipeline);
        QosProcessHandler handler = new QosProcessHandler("welcome", false);
        handler.decode(context, buf, Collections.emptyList());
        verify(pipeline).addLast(any(HttpServerCodec.class));
        verify(pipeline).addLast(any(HttpObjectAggregator.class));
        verify(pipeline).addLast(any(HttpProcessHandler.class));
        verify(pipeline).remove(handler);
    }

    @Test
    public void testDecodeTelnet() throws Exception {
        ByteBuf buf = Unpooled.wrappedBuffer(new byte[] {'A'});
        ChannelHandlerContext context = Mockito.mock(ChannelHandlerContext.class);
        ChannelPipeline pipeline = Mockito.mock(ChannelPipeline.class);
        Mockito.when(context.pipeline()).thenReturn(pipeline);
        QosProcessHandler handler = new QosProcessHandler("welcome", false);
        handler.decode(context, buf, Collections.emptyList());
        verify(pipeline).addLast(any(LineBasedFrameDecoder.class));
        verify(pipeline).addLast(any(StringDecoder.class));
        verify(pipeline).addLast(any(StringEncoder.class));
        verify(pipeline).addLast(any(TelnetProcessHandler.class));
        verify(pipeline).remove(handler);
    }


}
8c1036e76 add consul service discovery test (#5699)

 .../consul/ConsulServiceDiscoveryTest.java         | 105 +++++++++++++++++++++
 1 file changed, 105 insertions(+)
e234a8919 [Dubbo-5688] Fix timeout error when publish config to nacos (#5689)

 .../support/nacos/NacosDynamicConfigurationTest.java        | 13 +++++++++++++
 1 file changed, 13 insertions(+)
80646ba28 allow user to pass AsyncMethodInfo at runtime. (#5635)

 .../apache/dubbo/rpc/proxy/InvokerInvocationHandlerTest.java | 12 ++++++------
 1 file changed, 6 insertions(+), 6 deletions(-)
dubbo-cluster/src/test/java/org/apache/dubbo/rpc/cluster/loadbalance/RoundRobinLoadBalanceTest.java:131:                recycleTimeField = RoundRobinLoadBalance.class.getDeclaredField("RECYCLE_PERIOD");
dubbo-common/src/main/java/org/apache/dubbo/config/AbstractConfig.java:516:                            getClass().getDeclaredField(key);
dubbo-common/src/main/java/org/apache/dubbo/common/utils/PojoUtils.java:491:                            Field field = Throwable.class.getDeclaredField("detailMessage");
dubbo-common/src/main/java/org/apache/dubbo/common/utils/PojoUtils.java:606:            result = cls.getDeclaredField(fieldName);
dubbo-common/src/main/java/org/apache/dubbo/common/json/J2oVisitor.java:302:                        Field field = Throwable.class.getDeclaredField("detailMessage");
dubbo-common/src/test/java/org/apache/dubbo/common/utils/ReflectUtilsTest.java:251:        Field field = EmptyClass.class.getDeclaredField("set");
dubbo-common/src/test/java/org/apache/dubbo/common/utils/ReflectUtilsTest.java:253:        field = EmptyClass.class.getDeclaredField("property");
dubbo-common/src/test/java/org/apache/dubbo/common/config/EnvironmentConfigurationTest.java:66:            Field theEnvironmentField = processEnvironmentClass.getDeclaredField("theEnvironment");
dubbo-common/src/test/java/org/apache/dubbo/common/config/EnvironmentConfigurationTest.java:70:            Field theCaseInsensitiveEnvironmentField = processEnvironmentClass.getDeclaredField("theCaseInsensitiveEnvironment");
dubbo-common/src/test/java/org/apache/dubbo/common/config/EnvironmentConfigurationTest.java:79:                    Field field = cl.getDeclaredField("m");
dubbo-common/src/test/java/org/apache/dubbo/common/config/EnvironmentConfigurationTest.java:92:        Field field = env.getClass().getDeclaredField("m");
dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/MethodConfigTest.java:72:        Method[] methods = this.getClass().getDeclaredField("testField").getAnnotation(Reference.class).methods();
dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractConfigTest.java:900:            Field theEnvironmentField = processEnvironmentClass.getDeclaredField("theEnvironment");
dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractConfigTest.java:904:            Field theCaseInsensitiveEnvironmentField = processEnvironmentClass.getDeclaredField("theCaseInsensitiveEnvironment");
dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/AbstractConfigTest.java:913:                    Field field = cl.getDeclaredField("m");
dubbo-config/dubbo-config-api/src/test/java/org/apache/dubbo/config/ReferenceConfigTest.java:133:        Reference reference = getClass().getDeclaredField("innerTest").getAnnotation(Reference.class);
dubbo-configcenter/dubbo-configcenter-nacos/src/main/java/org/apache/dubbo/configcenter/support/nacos/NacosDynamicConfiguration.java:129:            Field field = configService.getClass().getDeclaredField("agent");
dubbo-metadata/dubbo-metadata-definition-protobuf/src/main/java/org/apache/dubbo/metadata/definition/protobuf/ProtobufTypeBuilder.java:52:            STRING_LIST_TYPE = ProtobufTypeBuilder.class.getDeclaredField("list").getGenericType();
dubbo-registry/dubbo-registry-default/src/test/java/org/apache/dubbo/registry/dubbo/RegistryDirectoryTest.java:144:        Field field = reg.getClass().getDeclaredField("queryMap");
dubbo-remoting/dubbo-remoting-etcd3/src/main/java/org/apache/dubbo/remoting/etcd/jetcd/JEtcdClientWrapper.java:605:            Field connectionField = client.getClass().getDeclaredField("connectionManager");
dubbo-remoting/dubbo-remoting-etcd3/src/test/java/org/apache/dubbo/remoting/etcd/jetcd/JEtcdClientTest.java:416:            Field connectionField = client.getClass().getDeclaredField("connectionManager");
dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/AppResponse.java:80:                Field stackTraceField = clazz.getDeclaredField("stackTrace");
dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/GenericImplFilter.java:180:                            Field field = Throwable.class.getDeclaredField("detailMessage");
dubbo-rpc/dubbo-rpc-api/src/test/java/org/apache/dubbo/rpc/filter/AccessLogFilterTest.java:64:        Field field = AccessLogFilter.class.getDeclaredField("LOG_ENTRIES");
dubbo-rpc/dubbo-rpc-dubbo/src/test/java/org/apache/dubbo/rpc/protocol/dubbo/ReferenceCountExchangeClientTest.java:246:                Field clientField = ReferenceCountExchangeClient.class.getDeclaredField("client");
dubbo-rpc/dubbo-rpc-dubbo/src/test/java/org/apache/dubbo/rpc/protocol/dubbo/ReferenceCountExchangeClientTest.java:280:            Field clientField = DubboInvoker.class.getDeclaredField("clients");
dubbo-rpc/dubbo-rpc-dubbo/src/test/java/org/apache/dubbo/rpc/protocol/dubbo/DubboInvokerAvilableTest.java:153:        Field field = DubboInvoker.class.getDeclaredField("clients");
dubbo-rpc/dubbo-rpc-thrift/src/main/java/org/apache/dubbo/rpc/protocol/thrift/ThriftCodec.java:352:                    field = clazz.getDeclaredField(fieldIdEnum.getFieldName());
dubbo-rpc/dubbo-rpc-thrift/src/test/java/org/apache/dubbo/rpc/protocol/thrift/ServiceMethodNotFoundTest.java:47:        Field field = processor.getClass().getSuperclass().getDeclaredField("processMap");

~~~

#### 8. bash (JSON string)

~~~
"c(){ echo \"== $2\"; grep -nwE \"$1\" $2 | grep -vE ':(import|package) '; }\nc protocol dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/CallbackServiceCodec.java\nc tracers dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/filter/TraceFilter.java\nc serverMap dubbo-rpc/dubbo-rpc-native-thrift/src/main/java/org/apache/dubbo/rpc/protocol/nativethrift/ThriftProtocol.java\nc factory dubbo-serialization/dubbo-serialization-fst/src/main/java/org/apache/dubbo/common/serialize/fst/FstFactory.java\ngrep -rnwE 'exportedServiceURLs|subscribedServiceURLs|serviceDefinitions' dubbo-metadata/dubbo-metadata-api/src dubbo-config/*/src dubbo-registry/*/src | grep -v 'String serviceDefinitions'\ngrep -rnE 'exportedServiceURLs|subscribedServiceURLs' --include=*.java -l . \nls dubbo-metadata/dubbo-metadata-definition-protobuf/src/test/java/org/apache/dubbo/metadata/definition/protobuf/; sed -n 30,120p dubbo-metadata/dubbo-metadata-definition-protobuf/src/test/java/org/apache/dubbo/metadata/definition/protobuf/ProtobufTypeBuilderTest.java\nls dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/server"
~~~

**Result 8**

~~~
exit code 0, 0.6s
== dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/CallbackServiceCodec.java
59:    private static final DubboProtocol protocol = DubboProtocol.getDubboProtocol();
104:        // add method, for verifying against method, automatic fallback (see dubbo protocol)
122:                    Exporter<?> exporter = protocol.export(invoker);
== dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/filter/TraceFilter.java
54:    private static final ConcurrentMap<String, Set<Channel>> tracers = new ConcurrentHashMap<>();
60:        Set<Channel> channels = tracers.computeIfAbsent(key, k -> new ConcurrentHashSet<>());
68:        Set<Channel> channels = tracers.get(key);
79:        if (tracers.size() > 0) {
81:            Set<Channel> channels = tracers.get(key);
84:                channels = tracers.get(key);
== dubbo-rpc/dubbo-rpc-native-thrift/src/main/java/org/apache/dubbo/rpc/protocol/nativethrift/ThriftProtocol.java
58:    private static final Map<String, TServer> serverMap = new HashMap<>();
98:                    if (serverMap.get(url.getAddress()) == null) {
142:        serverMap.put(url.getAddress(), thriftServer);
== dubbo-serialization/dubbo-serialization-fst/src/main/java/org/apache/dubbo/common/serialize/fst/FstFactory.java
29: * Fst object input/output factory
33:    private static final FstFactory factory = new FstFactory();
39:        return factory;
dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataService.java:69:    ConcurrentNavigableMap<String, SortedSet<URL>> exportedServiceURLs = new ConcurrentSkipListMap<>();
dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataService.java:80:    ConcurrentNavigableMap<String, SortedSet<URL>> subscribedServiceURLs = new ConcurrentSkipListMap<>();
dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataService.java:82:    ConcurrentNavigableMap<String, String> serviceDefinitions = new ConcurrentSkipListMap<>();
dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataService.java:86:        return getAllUnmodifiableServiceURLs(subscribedServiceURLs);
dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataService.java:107:            return getAllUnmodifiableServiceURLs(exportedServiceURLs);
dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataService.java:110:        return unmodifiableSortedSet(getServiceURLs(exportedServiceURLs, serviceKey, protocol));
dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataService.java:115:        return addURL(exportedServiceURLs, url);
dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataService.java:120:        return removeURL(exportedServiceURLs, url);
dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataService.java:125:        return addURL(subscribedServiceURLs, url);
dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataService.java:130:        return removeURL(subscribedServiceURLs, url);
dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataService.java:143:                serviceDefinitions.put(providerUrl.getServiceKey(), data);
dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataService.java:155:        return serviceDefinitions.get(URL.buildKey(interfaceName, group, version));
dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataService.java:160:        return serviceDefinitions.get(serviceKey);
dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataService.java:208:    private SortedSet<String> getServiceURLs(Map<String, SortedSet<URL>> exportedServiceURLs, String serviceKey,
dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataService.java:211:        SortedSet<URL> serviceURLs = exportedServiceURLs.get(serviceKey);
dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/BaseWritableMetadataService.java:40:    static ConcurrentNavigableMap<String, SortedSet<URL>> exportedServiceURLs = new ConcurrentSkipListMap<>();
dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/BaseWritableMetadataService.java:51:    final static ConcurrentNavigableMap<String, SortedSet<URL>> subscribedServiceURLs = new ConcurrentSkipListMap<>();
dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/BaseWritableMetadataService.java:53:    final static ConcurrentNavigableMap<String, String> serviceDefinitions = new ConcurrentSkipListMap<>();
dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/BaseWritableMetadataService.java:67:        return getAllUnmodifiableServiceURLs(subscribedServiceURLs);
dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/RemoteWritableMetadataService.java:182:        for (SortedSet<URL> urls : writableMetadataService.exportedServiceURLs.values()) {
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/report/support/AbstractMetadataReportTest.java:287:            store.put(providerMetadataIdentifier.getUniqueKey(KeyTypeEnum.UNIQUE_KEY), serviceDefinitions);
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/report/support/AbstractMetadataReportTest.java:344:            store.put(providerMetadataIdentifier.getUniqueKey(KeyTypeEnum.UNIQUE_KEY), serviceDefinitions);
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/test/JTestMetadataReport4Test.java:58:        store.put(providerMetadataIdentifier.getUniqueKey(KeyTypeEnum.UNIQUE_KEY), serviceDefinitions);
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/RemoteWritableMetadataServiceDelegateTest.java:101:        Assertions.assertTrue(getInMemoryWriableMetadataService().exportedServiceURLs.size() == 1);
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/RemoteWritableMetadataServiceDelegateTest.java:102:        Assertions.assertEquals(getInMemoryWriableMetadataService().exportedServiceURLs.get(url.getServiceKey()).first(), url);
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/RemoteWritableMetadataServiceDelegateTest.java:108:        int origSize = getInMemoryWriableMetadataService().subscribedServiceURLs.size();
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/RemoteWritableMetadataServiceDelegateTest.java:111:        int size = getInMemoryWriableMetadataService().subscribedServiceURLs.size();
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/RemoteWritableMetadataServiceDelegateTest.java:113:        Assertions.assertEquals(getInMemoryWriableMetadataService().subscribedServiceURLs.get(url.getServiceKey()).first(), url);
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/RemoteWritableMetadataServiceDelegateTest.java:119:        int origSize = getInMemoryWriableMetadataService().exportedServiceURLs.size();
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/RemoteWritableMetadataServiceDelegateTest.java:122:        int size = getInMemoryWriableMetadataService().exportedServiceURLs.size();
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/RemoteWritableMetadataServiceDelegateTest.java:124:        Assertions.assertEquals(getInMemoryWriableMetadataService().exportedServiceURLs.get(url.getServiceKey()).first(), url);
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/RemoteWritableMetadataServiceDelegateTest.java:127:        int unexportSize = getInMemoryWriableMetadataService().exportedServiceURLs.size();
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/RemoteWritableMetadataServiceDelegateTest.java:134:        int origSize = getInMemoryWriableMetadataService().subscribedServiceURLs.size();
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/RemoteWritableMetadataServiceDelegateTest.java:137:        int size = getInMemoryWriableMetadataService().subscribedServiceURLs.size();
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/RemoteWritableMetadataServiceDelegateTest.java:139:        Assertions.assertEquals(getInMemoryWriableMetadataService().subscribedServiceURLs.get(url.getServiceKey()).first(), url);
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/RemoteWritableMetadataServiceDelegateTest.java:143:        Assertions.assertTrue(getInMemoryWriableMetadataService().subscribedServiceURLs.size() == 0);
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/RemoteWritableMetadataServiceDelegateTest.java:208:        for (SortedSet<URL> tmp : getInMemoryWriableMetadataService().exportedServiceURLs.values()) {
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/RemoteWritableMetadataServiceDelegateTest.java:211:        if (!getInMemoryWriableMetadataService().subscribedServiceURLs.values().isEmpty()) {
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataServiceTest.java:71:        Assertions.assertTrue(inMemoryWritableMetadataService.exportedServiceURLs.size() == 1);
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataServiceTest.java:72:        Assertions.assertEquals(inMemoryWritableMetadataService.exportedServiceURLs.get(url.getServiceKey()).first(), url);
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataServiceTest.java:81:        Assertions.assertTrue(inMemoryWritableMetadataService.subscribedServiceURLs.size() == 1);
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataServiceTest.java:82:        Assertions.assertEquals(inMemoryWritableMetadataService.subscribedServiceURLs.get(url.getServiceKey()).first(), url);
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataServiceTest.java:91:        Assertions.assertTrue(inMemoryWritableMetadataService.exportedServiceURLs.size() == 1);
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataServiceTest.java:92:        Assertions.assertEquals(inMemoryWritableMetadataService.exportedServiceURLs.get(url.getServiceKey()).first(), url);
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataServiceTest.java:95:        Assertions.assertTrue(inMemoryWritableMetadataService.exportedServiceURLs.size() == 0);
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataServiceTest.java:104:        Assertions.assertTrue(inMemoryWritableMetadataService.subscribedServiceURLs.size() == 1);
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataServiceTest.java:105:        Assertions.assertEquals(inMemoryWritableMetadataService.subscribedServiceURLs.get(url.getServiceKey()).first(), url);
dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataServiceTest.java:108:        Assertions.assertTrue(inMemoryWritableMetadataService.subscribedServiceURLs.size() == 0);
./dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataService.java
./dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/BaseWritableMetadataService.java
./dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/RemoteWritableMetadataService.java
./dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/RemoteWritableMetadataServiceDelegateTest.java
./dubbo-metadata/dubbo-metadata-api/src/test/java/org/apache/dubbo/metadata/store/InMemoryWritableMetadataServiceTest.java
ProtobufTypeBuilderTest.java
model
import static org.hamcrest.CoreMatchers.is;
import static org.hamcrest.MatcherAssert.assertThat;

/**
 * 2019-07-01
 */
public class ProtobufTypeBuilderTest {
    @Test
    public void testProtobufBuilder() {
        // TEST Pb Service metaData builder
        FullServiceDefinition serviceDefinition = ServiceDefinitionBuilder.buildFullDefinition(ServiceInterface.class);
        MethodDefinition methodDefinition = serviceDefinition.getMethods().get(0);
        String parameterName = methodDefinition.getParameterTypes()[0];
        TypeDefinition typeDefinition = null;
        for (TypeDefinition type : serviceDefinition.getTypes()) {
            if (parameterName.equals(type.getType())) {
                typeDefinition = type;
                break;
            }
        }
        Map<String, TypeDefinition> propertiesMap = typeDefinition.getProperties();
        assertThat(propertiesMap.size(), is(11));
        assertThat(propertiesMap.containsKey("money"), is(true));
        assertThat(propertiesMap.get("money").getType(), equalTo("double"));
        assertThat(propertiesMap.containsKey("cash"), is(true));
        assertThat(propertiesMap.get("cash").getType(), equalTo("float"));
        assertThat(propertiesMap.containsKey("age"), is(true));
        assertThat(propertiesMap.get("age").getType(), equalTo("int"));
        assertThat(propertiesMap.containsKey("num"), is(true));
        assertThat(propertiesMap.get("num").getType(), equalTo("long"));
        assertThat(propertiesMap.containsKey("sex"), is(true));
        assertThat(propertiesMap.get("sex").getType(), equalTo("boolean"));
        assertThat(propertiesMap.containsKey("name"), is(true));
        assertThat(propertiesMap.get("name").getType(), equalTo("java.lang.String"));
        assertThat(propertiesMap.containsKey("msg"), is(true));
        assertThat(propertiesMap.get("msg").getType(), equalTo("com.google.protobuf.ByteString"));
        assertThat(propertiesMap.containsKey("phone"), is(true));
        assertThat(propertiesMap.get("phone").getType(), equalTo("java.util.List<org.apache.dubbo.metadata.definition.protobuf.model.GooglePB$PhoneNumber>"));
        assertThat(propertiesMap.containsKey("doubleMap"), is(true));
        assertThat(propertiesMap.get("doubleMap").getType(), equalTo("java.util.Map<java.lang.String, org.apache.dubbo.metadata.definition.protobuf.model.GooglePB$PhoneNumber>"));
        assertThat(propertiesMap.get("bytesList").getType(), equalTo("java.util.List<com.google.protobuf.ByteString>"));
        assertThat(propertiesMap.get("bytesMap").getType(), equalTo("java.util.Map<java.lang.String, com.google.protobuf.ByteString>"));
    }
}
handler

~~~

#### 9. bash

~~~
sed -n 36,66p dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/TelnetProcessHandler.java; f=dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/report/support/AbstractMetadataReport.java; sed -n 372,392p $f; f=dubbo-remoting/dubbo-remoting-http/src/main/java/org/apache/dubbo/remoting/http/servlet/DispatcherServlet.java; sed -n 32,66p $f; sed -n 478,525p dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java; sed -n 40,60p dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/DeprecatedFilter.java
~~~

**Result 9**

~~~
exit code 0, 0.3s
public class TelnetProcessHandler extends SimpleChannelInboundHandler<String> {

    private static final Logger log = LoggerFactory.getLogger(TelnetProcessHandler.class);
    private static CommandExecutor commandExecutor = new DefaultCommandExecutor();

    @Override
    protected void channelRead0(ChannelHandlerContext ctx, String msg) throws Exception {

        if (StringUtils.isBlank(msg)) {
            ctx.writeAndFlush(QosProcessHandler.prompt);
        } else {
            CommandContext commandContext = TelnetCommandDecoder.decode(msg);
            commandContext.setRemote(ctx.channel());

            try {
                String result = commandExecutor.execute(commandContext);
                if (StringUtils.isEquals(QosConstants.CLOSE, result)) {
                    ctx.writeAndFlush(getByeLabel()).addListener(ChannelFutureListener.CLOSE);
                } else {
                    ctx.writeAndFlush(result + QosConstants.BR_STR + QosProcessHandler.prompt);
                }
            } catch (NoSuchCommandException ex) {
                ctx.writeAndFlush(msg + " :no such command");
                ctx.writeAndFlush(QosConstants.BR_STR + QosProcessHandler.prompt);
                log.error("can not found command " + commandContext, ex);
            } catch (Exception ex) {
                ctx.writeAndFlush(msg + " :fail to execute commandContext by " + ex.getMessage());
                ctx.writeAndFlush(QosConstants.BR_STR + QosProcessHandler.prompt);
                log.error("execute commandContext got exception " + commandContext, ex);
            }
        }
        logger.info("start to publish all metadata.");
        this.doHandleMetadataCollection(allMetadataReports);
    }

    /**
     * between 2:00 am to 6:00 am, the time is random.
     *
     * @return
     */
    long calculateStartTime() {
        Calendar calendar = Calendar.getInstance();
        long nowMill = calendar.getTimeInMillis();
        calendar.set(Calendar.HOUR_OF_DAY, 0);
        calendar.set(Calendar.MINUTE, 0);
        calendar.set(Calendar.SECOND, 0);
        calendar.set(Calendar.MILLISECOND, 0);
        long subtract = calendar.getTimeInMillis() + ONE_DAY_IN_MIll - nowMill;
        return subtract + (FOUR_HOURS_IN_MIll / 2) + ThreadLocalRandom.current().nextInt(FOUR_HOURS_IN_MIll);
    }

    class MetadataReportRetry {
public class DispatcherServlet extends HttpServlet {

    private static final long serialVersionUID = 5766349180380479888L;
    private static final Map<Integer, HttpHandler> handlers = new ConcurrentHashMap<Integer, HttpHandler>();
    private static DispatcherServlet INSTANCE;

    public DispatcherServlet() {
        DispatcherServlet.INSTANCE = this;
    }

    public static void addHttpHandler(int port, HttpHandler processor) {
        handlers.put(port, processor);
    }

    public static void removeHttpHandler(int port) {
        handlers.remove(port);
    }

    public static DispatcherServlet getInstance() {
        return INSTANCE;
    }

    @Override
    protected void service(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        HttpHandler handler = handlers.get(request.getLocalPort());
        if (handler == null) {// service not found.
            response.sendError(HttpServletResponse.SC_NOT_FOUND, "Service not found.");
        } else {
            handler.handle(request, response);
        }
    }

}
                        }

                        Invoker<?> invoker = PROXY_FACTORY.getInvoker(ref, (Class) interfaceClass, registryURL.addParameterAndEncoded(EXPORT_KEY, url.toFullString()));
                        DelegateProviderMetaDataInvoker wrapperInvoker = new DelegateProviderMetaDataInvoker(invoker, this);

                        Exporter<?> exporter = protocol.export(wrapperInvoker);
                        exporters.add(exporter);
                    }
                } else {
                    if (logger.isInfoEnabled()) {
                        logger.info("Export dubbo service " + interfaceClass.getName() + " to url " + url);
                    }
                    Invoker<?> invoker = PROXY_FACTORY.getInvoker(ref, (Class) interfaceClass, url);
                    DelegateProviderMetaDataInvoker wrapperInvoker = new DelegateProviderMetaDataInvoker(invoker, this);

                    Exporter<?> exporter = protocol.export(wrapperInvoker);
                    exporters.add(exporter);
                }
                /**
                 * @since 2.7.0
                 * ServiceData Store
                 */
                WritableMetadataService metadataService = WritableMetadataService.getExtension(url.getParameter(METADATA_KEY, DEFAULT_METADATA_STORAGE_TYPE));
                if (metadataService != null) {
                    metadataService.publishServiceDefinition(url);
                }
            }
        }
        this.urls.add(url);
    }

    @SuppressWarnings({"unchecked", "rawtypes"})
    /**
     * always export injvm
     */
    private void exportLocal(URL url) {
        URL local = URLBuilder.from(url)
                .setProtocol(LOCAL_PROTOCOL)
                .setHost(LOCALHOST_VALUE)
                .setPort(0)
                .build();
        Exporter<?> exporter = protocol.export(
                PROXY_FACTORY.getInvoker(ref, (Class) interfaceClass, local));
        exporters.add(exporter);
        logger.info("Export dubbo service " + interfaceClass.getName() + " to local registry url : " + local);
    }

    /**
@Activate(group = CommonConstants.CONSUMER, value = DEPRECATED_KEY)
public class DeprecatedFilter implements Filter {

    private static final Logger LOGGER = LoggerFactory.getLogger(DeprecatedFilter.class);

    private static final Set<String> logged = new ConcurrentHashSet<String>();

    @Override
    public Result invoke(Invoker<?> invoker, Invocation invocation) throws RpcException {
        String key = invoker.getInterface().getName() + "." + invocation.getMethodName();
        if (!logged.contains(key)) {
            logged.add(key);
            if (invoker.getUrl().getMethodParameter(invocation.getMethodName(), DEPRECATED_KEY, false)) {
                LOGGER.error("The service method " + invoker.getInterface().getName() + "." + getMethodSignature(invocation) + " is DEPRECATED! Declare from " + invoker.getUrl());
            }
        }
        return invoker.invoke(invocation);
    }

    private String getMethodSignature(Invocation invocation) {
        StringBuilder buf = new StringBuilder(invocation.getMethodName());

~~~

**Solver note**

~~~
Most of the constants are private, so the visible contract is QosProcessHandler.PROMPT and DubboLogo.DUBBO. ProtobufTypeBuilder looks up its list field by name as a string and ignores failures, so a rename could break silently; I'm writing the tests first.


~~~

#### 10. edit

~~~
{
 "path": "dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/server/handler/TelnetProcessHandlerTest.java",
 "old": "QosProcessHandler.prompt);",
 "new": "QosProcessHandler.PROMPT);"
}
~~~

**Result 10**

~~~
Edited dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/server/handler/TelnetProcessHandlerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/server/QosConstantNamesTest.java",
 "content": "/*\n * Licensed to the Apache Software Foundation (ASF) under one or more\n * contributor license agreements.  See the NOTICE file distributed with\n * this work for additional information regarding copyright ownership.\n * The ASF licenses this file to You under the Apache License, Version 2.0\n * (the \"License\"); you may not use this file except in compliance with\n * the License.  You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\npackage org.apache.dubbo.qos.server;\n\nimport org.apache.dubbo.qos.server.handler.QosProcessHandler;\n\nimport org.junit.jupiter.api.Test;\n\nimport static org.junit.jupiter.api.Assertions.assertEquals;\nimport static org.junit.jupiter.api.Assertions.assertSame;\nimport static org.junit.jupiter.api.Assertions.assertTrue;\n\npublic class QosConstantNamesTest {\n\n    @Test\n    public void testConstants() {\n        assertEquals(\"dubbo>\", QosProcessHandler.PROMPT);\n        assertTrue(DubboLogo.DUBBO.contains(\"/____/\"));\n    }\n\n    @Test\n    @SuppressWarnings(\"deprecation\")\n    public void testDeprecatedNamesKeepTheirValue() {\n        assertSame(QosProcessHandler.PROMPT, QosProcessHandler.prompt);\n        assertSame(DubboLogo.DUBBO, DubboLogo.dubbo);\n    }\n}\n"
}
~~~

**Result 11**

~~~
Created dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/server/QosConstantNamesTest.java. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "dubbo-metadata/dubbo-metadata-definition-protobuf/src/test/java/org/apache/dubbo/metadata/definition/protobuf/ProtobufTypeBuilderTest.java",
 "old": "public class ProtobufTypeBuilderTest {\n",
 "new": "public class ProtobufTypeBuilderTest {\n    @Test\n    public void testStringListTypeIsResolved() throws Exception {\n        // resolved by field name, a failed lookup would be swallowed silently\n        java.lang.reflect.Field field = ProtobufTypeBuilder.class.getDeclaredField(\"STRING_LIST_TYPE\");\n        field.setAccessible(true);\n        assertThat(String.valueOf(field.get(null)), equalTo(\"java.util.List<java.lang.String>\"));\n    }\n\n"
}
~~~

**Result 12**

~~~
Edited dubbo-metadata/dubbo-metadata-definition-protobuf/src/test/java/org/apache/dubbo/metadata/definition/protobuf/ProtobufTypeBuilderTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
{
 "command": "mvn -o -q -pl dubbo-plugin/dubbo-qos -am test -DfailIfNoTests=false -Dtest='TelnetProcessHandlerTest,QosConstantNamesTest' 2>&1 | tail -25",
 "timeout_s": 900
}
~~~

**Result 13**

~~~
exit code 0, 85.4s
[ERROR] /testbed/dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/server/handler/TelnetProcessHandlerTest.java:[39,55] error: cannot find symbol
[ERROR]   symbol:   variable PROMPT
[ERROR]   location: class QosProcessHandler
[ERROR] /testbed/dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/server/QosConstantNamesTest.java:[31,48] error: cannot find symbol
[ERROR]   symbol:   variable PROMPT
[ERROR]   location: class QosProcessHandler
[ERROR] /testbed/dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/server/QosConstantNamesTest.java:[32,28] error: cannot find symbol
[ERROR]   symbol:   variable DUBBO
[ERROR]   location: class DubboLogo
[ERROR] /testbed/dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/server/QosConstantNamesTest.java:[38,36] error: cannot find symbol
[ERROR]   symbol:   variable PROMPT
[ERROR]   location: class QosProcessHandler
[ERROR] /testbed/dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/server/QosConstantNamesTest.java:[39,28] error: cannot find symbol
[ERROR]   symbol:   variable DUBBO
[ERROR]   location: class DubboLogo
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :dubbo-qos

~~~

**Assistant**

~~~
The tests fail for the expected reason. Now the renames.
~~~

#### 14. edit

~~~
{
 "path": "dubbo-cluster/src/main/java/org/apache/dubbo/rpc/cluster/router/script/ScriptRouter.java",
 "old": "ScriptEngine> engines =",
 "new": "ScriptEngine> ENGINES ="
}
~~~

**Result 14**

~~~
Edited dubbo-cluster/src/main/java/org/apache/dubbo/rpc/cluster/router/script/ScriptRouter.java (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "dubbo-cluster/src/main/java/org/apache/dubbo/rpc/cluster/router/script/ScriptRouter.java",
 "old": "return engines.",
 "new": "return ENGINES."
}
~~~

**Result 15**

~~~
Edited dubbo-cluster/src/main/java/org/apache/dubbo/rpc/cluster/router/script/ScriptRouter.java (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java",
 "old": "    private static final Optional<WatchService> watchService;",
 "new": "    private static final Optional<WatchService> WATCH_SERVICE;"
}
~~~

**Result 16**

~~~
Edited dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java",
 "old": "    private static final boolean basedPoolingWatchService;\n\n    private static final WatchEvent.Modifier[] modifiers;",
 "new": "    private static final boolean BASED_POOLING_WATCH_SERVICE;\n\n    private static final WatchEvent.Modifier[] MODIFIERS;"
}
~~~

**Result 17**

~~~
Edited dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java",
 "old": "    private static final Integer delay;",
 "new": "    private static final Integer DELAY;"
}
~~~

**Result 18**

~~~
Edited dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java",
 "old": "    private static final ThreadPoolExecutor watchEventsLoopThreadPool;\n\n    // static initialization\n    static {\n        watchService = newWatchService();\n        basedPoolingWatchService = detectPoolingBasedWatchService(watchService);\n        modifiers = initWatchEventModifiers();\n        delay = initDelay(modifiers);\n        watchEventsLoopThreadPool = newWatchEventsLoopThreadPool();",
 "new": "    private static final ThreadPoolExecutor WATCH_EVENTS_LOOP_THREAD_POOL;\n\n    // static initialization\n    static {\n        WATCH_SERVICE = newWatchService();\n        BASED_POOLING_WATCH_SERVICE = detectPoolingBasedWatchService(WATCH_SERVICE);\n        MODIFIERS = initWatchEventModifiers();\n        DELAY = initDelay(MODIFIERS);\n        WATCH_EVENTS_LOOP_THREAD_POOL = newWatchEventsLoopThreadPool();"
}
~~~

**Result 19**

~~~
Edited dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java",
 "old": "it indicates watchService was",
 "new": "it indicates WATCH_SERVICE was"
}
~~~

**Result 20**

~~~
Edited dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java",
 "old": "register(watchService.get(), INTEREST_PATH_KINDS, modifiers)",
 "new": "register(WATCH_SERVICE.get(), INTEREST_PATH_KINDS, MODIFIERS)"
}
~~~

**Result 21**

~~~
Edited dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java",
 "old": "        watchService.ifPresent(",
 "new": "        WATCH_SERVICE.ifPresent("
}
~~~

**Result 22**

~~~
Edited dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java",
 "old": "        return delay;",
 "new": "        return DELAY;"
}
~~~

**Result 23**

~~~
Edited dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java",
 "old": "        return basedPoolingWatchService;",
 "new": "        return BASED_POOLING_WATCH_SERVICE;"
}
~~~

**Result 24**

~~~
Edited dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java",
 "old": "        return watchEventsLoopThreadPool;",
 "new": "        return WATCH_EVENTS_LOOP_THREAD_POOL;"
}
~~~

**Result 25**

~~~
Edited dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "dubbo-common/src/main/java/org/apache/dubbo/common/json/GenericJSONConverter.java",
 "old": "GlobalEncoderMap",
 "new": "GLOBAL_ENCODER_MAP",
 "replace_all": true
}
~~~

**Result 26**

~~~
Edited dubbo-common/src/main/java/org/apache/dubbo/common/json/GenericJSONConverter.java (27 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "dubbo-common/src/main/java/org/apache/dubbo/common/json/GenericJSONConverter.java",
 "old": "GlobalDecoderMap",
 "new": "GLOBAL_DECODER_MAP",
 "replace_all": true
}
~~~

**Result 27**

~~~
Edited dubbo-common/src/main/java/org/apache/dubbo/common/json/GenericJSONConverter.java (28 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "dubbo-common/src/main/java/org/apache/dubbo/common/utils/ReflectUtils.java",
 "old": "Signature_METHODS_CACHE",
 "new": "SIGNATURE_METHODS_CACHE",
 "replace_all": true
}
~~~

**Result 28**

~~~
Edited dubbo-common/src/main/java/org/apache/dubbo/common/utils/ReflectUtils.java (3 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "dubbo-common/src/main/java/org/apache/dubbo/rpc/model/ApplicationModel.java",
 "old": "ExtensionLoader<FrameworkExt> loader =",
 "new": "ExtensionLoader<FrameworkExt> LOADER ="
}
~~~

**Result 29**

~~~
Edited dubbo-common/src/main/java/org/apache/dubbo/rpc/model/ApplicationModel.java (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "dubbo-common/src/main/java/org/apache/dubbo/rpc/model/ApplicationModel.java",
 "old": ") loader.getExtension(",
 "new": ") LOADER.getExtension(",
 "replace_all": true
}
~~~

**Result 30**

~~~
Edited dubbo-common/src/main/java/org/apache/dubbo/rpc/model/ApplicationModel.java (3 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java",
 "old": "private static final Protocol protocol =",
 "new": "private static final Protocol PROTOCOL ="
}
~~~

**Result 31**

~~~
Edited dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java",
 "old": "= protocol.export(",
 "new": "= PROTOCOL.export(",
 "replace_all": true
}
~~~

**Result 32**

~~~
Edited dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java (3 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "dubbo-container/dubbo-container-api/src/main/java/org/apache/dubbo/container/Main.java",
 "old": "ExtensionLoader<Container> loader =",
 "new": "ExtensionLoader<Container> LOADER ="
}
~~~

**Result 33**

~~~
Edited dubbo-container/dubbo-container-api/src/main/java/org/apache/dubbo/container/Main.java (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "dubbo-container/dubbo-container-api/src/main/java/org/apache/dubbo/container/Main.java",
 "old": " loader.getDefaultExtensionName(",
 "new": " LOADER.getDefaultExtensionName("
}
~~~

**Result 34**

~~~
Edited dubbo-container/dubbo-container-api/src/main/java/org/apache/dubbo/container/Main.java (1 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "dubbo-container/dubbo-container-api/src/main/java/org/apache/dubbo/container/Main.java",
 "old": "(loader.getExtension(",
 "new": "(LOADER.getExtension("
}
~~~

**Result 35**

~~~
Edited dubbo-container/dubbo-container-api/src/main/java/org/apache/dubbo/container/Main.java (1 replacement(s)).
~~~

#### 36. edit

~~~
{
 "path": "dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/report/support/AbstractMetadataReport.java",
 "old": "_IN_MIll",
 "new": "_IN_MILLISECONDS",
 "replace_all": true
}
~~~

**Result 36**

~~~
Edited dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/report/support/AbstractMetadataReport.java (6 replacement(s)).
~~~

#### 37. edit

~~~
{
 "path": "dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/BaseWritableMetadataService.java",
 "old": "    static ConcurrentNavigableMap<String, SortedSet<URL>> exportedServiceURLs =",
 "new": "    final static ConcurrentNavigableMap<String, SortedSet<URL>> EXPORTED_SERVICE_URLS ="
}
~~~

**Result 37**

~~~
Edited dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/BaseWritableMetadataService.java (1 replacement(s)).
~~~

#### 38. edit

~~~
{
 "path": "dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/BaseWritableMetadataService.java",
 "old": "subscribedServiceURLs",
 "new": "SUBSCRIBED_SERVICE_URLS",
 "replace_all": true
}
~~~

**Result 38**

~~~
Edited dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/BaseWritableMetadataService.java (2 replacement(s)).
~~~

#### 39. edit

~~~
{
 "path": "dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/BaseWritableMetadataService.java",
 "old": "serviceDefinitions",
 "new": "SERVICE_DEFINITIONS"
}
~~~

**Result 39**

~~~
Edited dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/BaseWritableMetadataService.java (1 replacement(s)).
~~~

#### 40. edit

~~~
{
 "path": "dubbo-metadata/dubbo-metadata-definition-protobuf/src/main/java/org/apache/dubbo/metadata/definition/protobuf/ProtobufTypeBuilder.java",
 "old": "List<String> list = null;",
 "new": "List<String> LIST = null;"
}
~~~

**Result 40**

~~~
Edited dubbo-metadata/dubbo-metadata-definition-protobuf/src/main/java/org/apache/dubbo/metadata/definition/protobuf/ProtobufTypeBuilder.java (1 replacement(s)).
~~~

#### 41. edit

~~~
{
 "path": "dubbo-metadata/dubbo-metadata-definition-protobuf/src/main/java/org/apache/dubbo/metadata/definition/protobuf/ProtobufTypeBuilder.java",
 "old": "getDeclaredField(\"list\")",
 "new": "getDeclaredField(\"LIST\")"
}
~~~

**Result 41**

~~~
Edited dubbo-metadata/dubbo-metadata-definition-protobuf/src/main/java/org/apache/dubbo/metadata/definition/protobuf/ProtobufTypeBuilder.java (1 replacement(s)).
~~~

#### 42. edit

~~~
{
 "path": "dubbo-monitor/dubbo-monitor-api/src/main/java/org/apache/dubbo/monitor/support/AbstractMonitorFactory.java",
 "old": "ExecutorService executor =",
 "new": "ExecutorService EXECUTOR ="
}
~~~

**Result 42**

~~~
Edited dubbo-monitor/dubbo-monitor-api/src/main/java/org/apache/dubbo/monitor/support/AbstractMonitorFactory.java (1 replacement(s)).
~~~

#### 43. edit

~~~
{
 "path": "dubbo-monitor/dubbo-monitor-api/src/main/java/org/apache/dubbo/monitor/support/AbstractMonitorFactory.java",
 "old": "(key), executor);",
 "new": "(key), EXECUTOR);"
}
~~~

**Result 43**

~~~
Edited dubbo-monitor/dubbo-monitor-api/src/main/java/org/apache/dubbo/monitor/support/AbstractMonitorFactory.java (1 replacement(s)).
~~~

#### 44. edit

~~~
{
 "path": "dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/DubboLogo.java",
 "old": "    public static final String dubbo =\n",
 "new": "    public static final String DUBBO =\n"
}
~~~

**Result 44**

~~~
Edited dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/DubboLogo.java (1 replacement(s)).
~~~

#### 45. edit

~~~
{
 "path": "dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/DubboLogo.java",
 "old": "\\\\____/   \" + System.lineSeparator();\n",
 "new": "\\\\____/   \" + System.lineSeparator();\n\n    /**\n     * @deprecated use {@link #DUBBO} instead\n     */\n    @Deprecated\n    public static final String dubbo = DUBBO;\n"
}
~~~

**Result 45**

~~~
Edited dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/DubboLogo.java (1 replacement(s)).
~~~

#### 46. edit

~~~
{
 "path": "dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/Server.java",
 "old": "DubboLogo.dubbo;",
 "new": "DubboLogo.DUBBO;"
}
~~~

**Result 46**

~~~
Edited dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/Server.java (1 replacement(s)).
~~~

#### 47. edit

~~~
{
 "path": "dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/QosProcessHandler.java",
 "old": "    public static final String prompt = \"dubbo>\";\n",
 "new": "    public static final String PROMPT = \"dubbo>\";\n\n    /**\n     * @deprecated use {@link #PROMPT} instead\n     */\n    @Deprecated\n    public static final String prompt = PROMPT;\n"
}
~~~

**Result 47**

~~~
Edited dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/QosProcessHandler.java (1 replacement(s)).
~~~

#### 48. edit

~~~
{
 "path": "dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/QosProcessHandler.java",
 "old": "(prompt.getBytes())",
 "new": "(PROMPT.getBytes())"
}
~~~

**Result 48**

~~~
Edited dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/QosProcessHandler.java (1 replacement(s)).
~~~

#### 49. edit

~~~
{
 "path": "dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/TelnetProcessHandler.java",
 "old": "QosProcessHandler.prompt",
 "new": "QosProcessHandler.PROMPT",
 "replace_all": true
}
~~~

**Result 49**

~~~
Edited dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/TelnetProcessHandler.java (4 replacement(s)).
~~~

#### 50. edit

~~~
{
 "path": "dubbo-remoting/dubbo-remoting-http/src/main/java/org/apache/dubbo/remoting/http/servlet/DispatcherServlet.java",
 "old": "HttpHandler> handlers =",
 "new": "HttpHandler> HANDLERS ="
}
~~~

**Result 50**

~~~
Edited dubbo-remoting/dubbo-remoting-http/src/main/java/org/apache/dubbo/remoting/http/servlet/DispatcherServlet.java (1 replacement(s)).
~~~

#### 51. edit

~~~
{
 "path": "dubbo-remoting/dubbo-remoting-http/src/main/java/org/apache/dubbo/remoting/http/servlet/DispatcherServlet.java",
 "old": " handlers.",
 "new": " HANDLERS.",
 "replace_all": true
}
~~~

**Result 51**

~~~
Edited dubbo-remoting/dubbo-remoting-http/src/main/java/org/apache/dubbo/remoting/http/servlet/DispatcherServlet.java (3 replacement(s)).
~~~

#### 52. edit

~~~
{
 "path": "dubbo-remoting/dubbo-remoting-netty4/src/main/java/org/apache/dubbo/remoting/transport/netty4/NettyClient.java",
 "old": "EventLoopGroup eventLoopGroup =",
 "new": "EventLoopGroup EVENT_LOOP_GROUP ="
}
~~~

**Result 52**

~~~
Edited dubbo-remoting/dubbo-remoting-netty4/src/main/java/org/apache/dubbo/remoting/transport/netty4/NettyClient.java (1 replacement(s)).
~~~

#### 53. edit

~~~
{
 "path": "dubbo-remoting/dubbo-remoting-netty4/src/main/java/org/apache/dubbo/remoting/transport/netty4/NettyClient.java",
 "old": ".group(eventLoopGroup)",
 "new": ".group(EVENT_LOOP_GROUP)"
}
~~~

**Result 53**

~~~
Edited dubbo-remoting/dubbo-remoting-netty4/src/main/java/org/apache/dubbo/remoting/transport/netty4/NettyClient.java (1 replacement(s)).
~~~

#### 54. edit

~~~
{
 "path": "dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/DeprecatedFilter.java",
 "old": "Set<String> logged =",
 "new": "Set<String> LOGGED ="
}
~~~

**Result 54**

~~~
Edited dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/DeprecatedFilter.java (1 replacement(s)).
~~~

#### 55. edit

~~~
{
 "path": "dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/DeprecatedFilter.java",
 "old": "        if (!logged.contains(key)) {\n            logged.add(key);",
 "new": "        if (!LOGGED.contains(key)) {\n            LOGGED.add(key);"
}
~~~

**Result 55**

~~~
Edited dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/DeprecatedFilter.java (1 replacement(s)).
~~~

#### 56. edit

~~~
{
 "path": "dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/CallbackServiceCodec.java",
 "old": "DubboProtocol protocol =",
 "new": "DubboProtocol PROTOCOL ="
}
~~~

**Result 56**

~~~
Edited dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/CallbackServiceCodec.java (1 replacement(s)).
~~~

#### 57. edit

~~~
{
 "path": "dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/CallbackServiceCodec.java",
 "old": "= protocol.export(",
 "new": "= PROTOCOL.export("
}
~~~

**Result 57**

~~~
Edited dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/CallbackServiceCodec.java (1 replacement(s)).
~~~

#### 58. edit

~~~
{
 "path": "dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/filter/TraceFilter.java",
 "old": "tracers",
 "new": "TRACERS",
 "replace_all": true
}
~~~

**Result 58**

~~~
Edited dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/filter/TraceFilter.java (6 replacement(s)).
~~~

#### 59. edit

~~~
{
 "path": "dubbo-rpc/dubbo-rpc-native-thrift/src/main/java/org/apache/dubbo/rpc/protocol/nativethrift/ThriftProtocol.java",
 "old": "serverMap",
 "new": "SERVER_MAP",
 "replace_all": true
}
~~~

**Result 59**

~~~
Edited dubbo-rpc/dubbo-rpc-native-thrift/src/main/java/org/apache/dubbo/rpc/protocol/nativethrift/ThriftProtocol.java (3 replacement(s)).
~~~

#### 60. edit

~~~
{
 "path": "dubbo-serialization/dubbo-serialization-fst/src/main/java/org/apache/dubbo/common/serialize/fst/FstFactory.java",
 "old": "FstFactory factory =",
 "new": "FstFactory FACTORY ="
}
~~~

**Result 60**

~~~
Edited dubbo-serialization/dubbo-serialization-fst/src/main/java/org/apache/dubbo/common/serialize/fst/FstFactory.java (1 replacement(s)).
~~~

#### 61. edit

~~~
{
 "path": "dubbo-serialization/dubbo-serialization-fst/src/main/java/org/apache/dubbo/common/serialize/fst/FstFactory.java",
 "old": "return factory;",
 "new": "return FACTORY;"
}
~~~

**Result 61**

~~~
Edited dubbo-serialization/dubbo-serialization-fst/src/main/java/org/apache/dubbo/common/serialize/fst/FstFactory.java (1 replacement(s)).
~~~

#### 62. bash

~~~
{
 "command": "git status --short; git diff --stat | tail -1\nmvn -o -pl dubbo-cluster,dubbo-common,dubbo-config/dubbo-config-api,dubbo-container/dubbo-container-api,dubbo-metadata/dubbo-metadata-api,dubbo-metadata/dubbo-metadata-definition-protobuf,dubbo-monitor/dubbo-monitor-api,dubbo-plugin/dubbo-qos,dubbo-remoting/dubbo-remoting-http,dubbo-remoting/dubbo-remoting-netty4,dubbo-rpc/dubbo-rpc-api,dubbo-rpc/dubbo-rpc-dubbo,dubbo-rpc/dubbo-rpc-native-thrift,dubbo-serialization/dubbo-serialization-fst -am test --fail-at-end -DfailIfNoTests=false -Dtest='TelnetProcessHandlerTest,QosConstantNamesTest,QosProcessHandlerTest,ProtobufTypeBuilderTest,FileSystemDynamicConfigurationTest,JSONTest,ReflectUtilsTest,ApplicationModelTest,ServiceConfigTest,ScriptRouterTest,AbstractMetadataReportTest,InMemoryWritableMetadataServiceTest,RemoteWritable*Test,AbstractMonitorFactoryTest,DeprecatedFilterTest,TraceFilterTest,ThriftProtocolTest,DubboProtocolTest,ExplicitCallbackTest,NettyClientTest,ClientReconnectTest,*HttpBinderTest,Fst*Test' > /tmp/o.log 2>&1; grep -E 'Tests run|ERROR|SUCCESS|FAILURE|SKIPPED' /tmp/o.log | cut -c1-220 | tail -90",
 "timeout_s": 1800
}
~~~

**Result 62**

~~~
exit code 0, 312.1s
 M dubbo-cluster/src/main/java/org/apache/dubbo/rpc/cluster/router/script/ScriptRouter.java
 M dubbo-common/src/main/java/org/apache/dubbo/common/config/configcenter/file/FileSystemDynamicConfiguration.java
 M dubbo-common/src/main/java/org/apache/dubbo/common/json/GenericJSONConverter.java
 M dubbo-common/src/main/java/org/apache/dubbo/common/utils/ReflectUtils.java
 M dubbo-common/src/main/java/org/apache/dubbo/rpc/model/ApplicationModel.java
 M dubbo-config/dubbo-config-api/src/main/java/org/apache/dubbo/config/ServiceConfig.java
 M dubbo-container/dubbo-container-api/src/main/java/org/apache/dubbo/container/Main.java
 M dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/report/support/AbstractMetadataReport.java
 M dubbo-metadata/dubbo-metadata-api/src/main/java/org/apache/dubbo/metadata/store/BaseWritableMetadataService.java
 M dubbo-metadata/dubbo-metadata-definition-protobuf/src/main/java/org/apache/dubbo/metadata/definition/protobuf/ProtobufTypeBuilder.java
 M dubbo-metadata/dubbo-metadata-definition-protobuf/src/test/java/org/apache/dubbo/metadata/definition/protobuf/ProtobufTypeBuilderTest.java
 M dubbo-monitor/dubbo-monitor-api/src/main/java/org/apache/dubbo/monitor/support/AbstractMonitorFactory.java
 M dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/DubboLogo.java
 M dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/Server.java
 M dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/QosProcessHandler.java
 M dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/server/handler/TelnetProcessHandler.java
 M dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/server/handler/TelnetProcessHandlerTest.java
 M dubbo-remoting/dubbo-remoting-http/src/main/java/org/apache/dubbo/remoting/http/servlet/DispatcherServlet.java
 M dubbo-remoting/dubbo-remoting-netty4/src/main/java/org/apache/dubbo/remoting/transport/netty4/NettyClient.java
 M dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/DeprecatedFilter.java
 M dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/CallbackServiceCodec.java
 M dubbo-rpc/dubbo-rpc-dubbo/src/main/java/org/apache/dubbo/rpc/protocol/dubbo/filter/TraceFilter.java
 M dubbo-rpc/dubbo-rpc-native-thrift/src/main/java/org/apache/dubbo/rpc/protocol/nativethrift/ThriftProtocol.java
 M dubbo-serialization/dubbo-serialization-fst/src/main/java/org/apache/dubbo/common/serialize/fst/FstFactory.java
?? dubbo-plugin/dubbo-qos/src/test/java/org/apache/dubbo/qos/server/QosConstantNamesTest.java
 24 files changed, 151 insertions(+), 131 deletions(-)
[INFO] Tests run: 36, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.643 s - in org.apache.dubbo.common.utils.ReflectUtilsTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.322 s - in org.apache.dubbo.common.json.JSONTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 5.224 s - in org.apache.dubbo.common.config.configcenter.file.FileSystemDynamicConfigurationTest
[INFO] Tests run: 48, Failures: 0, Errors: 0, Skipped: 0
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 4.598 s - in org.apache.dubbo.remoting.transport.netty4.ClientReconnectTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.644 s - in org.apache.dubbo.remoting.http.tomcat.TomcatHttpBinderTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.672 s - in org.apache.dubbo.remoting.http.jetty.JettyHttpBinderTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.499 s - in org.apache.dubbo.rpc.filter.DeprecatedFilterTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.797 s - in org.apache.dubbo.rpc.cluster.router.script.ScriptRouterTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 47.51 s - in org.apache.dubbo.rpc.protocol.dubbo.DubboProtocolTest
[WARNING] Tests run: 5, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 43.409 s - in org.apache.dubbo.rpc.protocol.dubbo.ExplicitCallbackTest
[WARNING] Tests run: 13, Failures: 0, Errors: 0, Skipped: 1
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.148 s - in org.apache.dubbo.rpc.protocol.nativethrift.ThriftProtocolTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 10.712 s - in org.apache.dubbo.metadata.report.support.AbstractMetadataReportTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.04 s - in org.apache.dubbo.metadata.InMemoryWritableMetadataServiceTest
[INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.771 s - in org.apache.dubbo.metadata.store.RemoteWritableMetadataServiceDelegateTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 s - in org.apache.dubbo.metadata.store.InMemoryWritableMetadataServiceTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.034 s - in org.apache.dubbo.metadata.store.RemoteWritableMeatadataServiceTest
[INFO] Tests run: 32, Failures: 0, Errors: 0, Skipped: 0
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 6.405 s - in org.apache.dubbo.monitor.support.AbstractMonitorFactoryTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0
[WARNING] Tests run: 13, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 5.43 s - in org.apache.dubbo.config.ServiceConfigTest
[WARNING] Tests run: 13, Failures: 0, Errors: 0, Skipped: 1
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.84 s - in org.apache.dubbo.qos.server.handler.QosProcessHandlerTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.962 s - in org.apache.dubbo.qos.server.handler.TelnetProcessHandlerTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.033 s - in org.apache.dubbo.qos.server.QosConstantNamesTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.734 s - in org.apache.dubbo.metadata.definition.protobuf.ProtobufTypeBuilderTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
[INFO] dubbo-parent ....................................... SUCCESS [  4.561 s]
[INFO] dubbo-common ....................................... SUCCESS [ 27.352 s]
[INFO] dubbo-container .................................... SUCCESS [  0.207 s]
[INFO] dubbo-container-api ................................ SUCCESS [  2.312 s]
[INFO] dubbo-serialization ................................ SUCCESS [  0.071 s]
[INFO] dubbo-serialization-api ............................ SUCCESS [  0.836 s]
[INFO] dubbo-serialization-hessian2 ....................... SUCCESS [  0.561 s]
[INFO] dubbo-remoting ..................................... SUCCESS [  0.058 s]
[INFO] dubbo-remoting-api ................................. SUCCESS [  0.586 s]
[INFO] dubbo-remoting-mina ................................ SUCCESS [  0.455 s]
[INFO] dubbo-remoting-netty4 .............................. SUCCESS [ 10.407 s]
[INFO] dubbo-remoting-http ................................ SUCCESS [  9.441 s]
[INFO] dubbo-remoting-zookeeper ........................... SUCCESS [  1.508 s]
[INFO] dubbo-remoting-etcd3 ............................... SUCCESS [  2.053 s]
[INFO] dubbo-rpc .......................................... SUCCESS [  0.081 s]
[INFO] dubbo-rpc-api ...................................... SUCCESS [  9.367 s]
[INFO] dubbo-cluster ...................................... SUCCESS [  9.904 s]
[INFO] dubbo-serialization-jdk ............................ SUCCESS [  0.627 s]
[INFO] dubbo-rpc-dubbo .................................... SUCCESS [01:43 min]
[INFO] dubbo-rpc-injvm .................................... SUCCESS [  0.869 s]
[INFO] dubbo-rpc-rmi ...................................... SUCCESS [  0.634 s]
[INFO] dubbo-rpc-hessian .................................. SUCCESS [  0.882 s]
[INFO] dubbo-rpc-native-thrift ............................ SUCCESS [  7.276 s]
[INFO] dubbo-configcenter ................................. SUCCESS [  0.205 s]
[INFO] dubbo-configcenter-zookeeper ....................... SUCCESS [  1.036 s]
[INFO] dubbo-metadata ..................................... SUCCESS [  0.033 s]
[INFO] dubbo-metadata-api ................................. SUCCESS [ 22.496 s]
[INFO] dubbo-registry ..................................... SUCCESS [  0.138 s]
[INFO] dubbo-registry-api ................................. SUCCESS [ 10.730 s]
[INFO] dubbo-monitor ...................................... SUCCESS [  0.124 s]
[INFO] dubbo-monitor-api .................................. SUCCESS [ 11.999 s]
[INFO] dubbo-filter ....................................... SUCCESS [  0.195 s]
[INFO] dubbo-filter-validation ............................ SUCCESS [  0.671 s]
[INFO] dubbo-filter-cache ................................. SUCCESS [  0.413 s]
[INFO] dubbo-rpc-rest ..................................... SUCCESS [  0.742 s]
[INFO] dubbo-registry-multicast ........................... SUCCESS [  0.417 s]
[INFO] dubbo-registry-zookeeper ........................... SUCCESS [  0.725 s]
[INFO] dubbo-registry-nacos ............................... SUCCESS [  0.950 s]
[INFO] dubbo-registry-eureka .............................. SUCCESS [  4.584 s]
[INFO] dubbo-registry-etcd3 ............................... SUCCESS [  1.756 s]
[INFO] dubbo-registry-consul .............................. SUCCESS [  1.143 s]
[INFO] dubbo-metadata-report-zookeeper .................... SUCCESS [  1.462 s]
[INFO] dubbo-metadata-report-etcd ......................... SUCCESS [  1.540 s]
[INFO] dubbo-metadata-report-nacos ........................ SUCCESS [  0.551 s]
[INFO] dubbo-metadata-report-redis ........................ SUCCESS [  0.474 s]
[INFO] dubbo-configcenter-nacos ........................... SUCCESS [  0.423 s]
[INFO] dubbo-configcenter-consul .......................... SUCCESS [  0.751 s]
[INFO] dubbo-config ....................................... SUCCESS [  0.098 s]
[INFO] dubbo-config-api ................................... SUCCESS [ 15.394 s]
[INFO] dubbo-plugin ....................................... SUCCESS [  0.171 s]
[INFO] dubbo-qos .......................................... SUCCESS [ 17.247 s]
[INFO] dubbo-serialization-fst ............................ SUCCESS [  2.887 s]
[INFO] dubbo-metadata-definition-protobuf ................. SUCCESS [ 12.308 s]
[INFO] BUILD SUCCESS

~~~

**Assistant**

~~~
The constants in all the source files the issue lists now use upper case with underscores, and behaviour is unchanged. The affected modules compile, and the related tests I selected in them pass; I didn't run the full test suite.

**Renames**
- **dubbo-common:**
  - `FileSystemDynamicConfiguration`: `WATCH_SERVICE`, `BASED_POOLING_WATCH_SERVICE`, `MODIFIERS`, `DELAY`, `WATCH_EVENTS_LOOP_THREAD_POOL`
  - `GenericJSONConverter`: `GLOBAL_ENCODER_MAP`, `GLOBAL_DECODER_MAP`
  - `ReflectUtils`: `SIGNATURE_METHODS_CACHE`
  - `ApplicationModel`: `LOADER`
- **Metadata:**
  - `AbstractMetadataReport`: `ONE_DAY_IN_MILLISECONDS`, `FOUR_HOURS_IN_MILLISECONDS`
  - `BaseWritableMetadataService`: `EXPORTED_SERVICE_URLS` (now also `final`), `SUBSCRIBED_SERVICE_URLS`, `SERVICE_DEFINITIONS`
  - `ProtobufTypeBuilder`: `LIST`
- **QoS:** `DubboLogo.DUBBO` and `QosProcessHandler.PROMPT`, with `Server` and `TelnetProcessHandler` updated to use them.
- **Others:** `ENGINES`, `PROTOCOL` (in both `ServiceConfig` and `CallbackServiceCodec`), `LOADER` (in `Main`), `EXECUTOR`, `HANDLERS`, `EVENT_LOOP_GROUP`, `LOGGED`, `TRACERS`, `SERVER_MAP`, `FACTORY`.

**Worth checking in review**
- **Field looked up by name:** `ProtobufTypeBuilder` finds its `list` field by name in a string and ignores a failed lookup. I updated that string too, and added a test for it.
- **Old public names kept:** `QosProcessHandler.prompt` and `DubboLogo.dubbo` were public, so they remain as `@Deprecated` aliases. External code and the existing telnet test still compile. You can delete them if you don't need compatibility.
- **Left alone:** `logger`/`log` and `serialVersionUID` keep their conventional names. I also left static fields not declared `final`, such as `ReflectUtils.primitiveDefaults`. `AbstractRegistryFactory.destroyed` is `static final` too, but the issue doesn't list that file.

I also switched `TelnetProcessHandlerTest` to `PROMPT` and added `QosConstantNamesTest`; like the protobuf test, these are test-file changes and won't be in the patch.
~~~

Session completed.
