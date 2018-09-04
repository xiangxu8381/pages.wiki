  @InjectMocks
  private ServiceImpl service;
  
  @Mock
  private Bean bean；
	
  @Rule
  public ExpectedException expectedEx = ExpectedException.none();
	
  when(条件).thenReturn(Optional.of(Boolean.TRUE));
  MockitoAnnotations.initMocks(this); // 在@Before setup中初始化所有 mock 对象