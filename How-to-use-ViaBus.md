0. 在模块的 build.gradle 添加如下依赖
```
implementation "com.kunminx.viabus:viabus-android:0.2.9"
```

**1. 定义用于发送请求的接口**。接口继承于 IRequest，如：
```
public interface INoteRequest extends IRequest{
    void queryList();
    void insert(NoteBean bean);
    ...
}
```

**2. 定义 bus**，用于支持请求接口的访问。如：
```
public class NoteBus extends BaseBus {
    public static INoteRequest note() {
        return (INoteRequest) getRequest(INoteRequest.class);
    }
    ...
}
```

**3. 在 ui 中注册成为响应接收者**。通过 bus 发送数据请求。在响应回调中，依据响应码实现 ui 逻辑的处理。
```
public class NoteListFragment extends Fragment implements IResponse {
    @Override
    public View onCreateView(LayoutInflater inf, ViewGroup cont, Bundle bundle) {
        //注册成为响应接收者
	NoteBus.registerResponseObserver(this);
        //发送数据请求
	NoteBus.note().queryList();
    }

    @Override //依据响应码处理 ui 逻辑
    public void onResult(Result testResult) {
        int resultCode = testResult.getResultCode();
        switch (resultCode) {
            case NoteResultCode.QUERY_LIST:
                beanList = (List<NoteBean>) testResult.getResultObject();
                mAdapter.refresh(beanList);
                ...
		
    @Override
    public void onDestroy() {
        //解除注册
        NoteBus.unregisterResponseObserver(this);
    }
}
```

**4. 在模块管理类中，将业务注册成为请求处理者**。
```
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        NoteBusiness noteBusiness = new NoteBusiness();
        noteBusiness.init(getApplicationContext());
        NoteBus.registerRequestHandler(noteBusiness);
        ...
    }
```

**5. 在业务中异步处理各种请求**，发送进度消息，或返回结果数据。业务继承于 BaseBusiness。
```
public class NoteBusiness extends BaseBusiness<NoteBus> implements INoteRequest {
    @Override
    public void queryList() {
        handleRequest((e) -> {
            List<NoteBean> list = mDataBase.getList(null, null);
	    ... //发送进度消息
	    sendMessage(e, new Result(NoteResultCode.PROGRESS, bean.getId()));
	    ... //返回结果数据
            return new Result(NoteResultCode.QUERY_LIST, list); 
        });
    }

    @Override
    public void insert(NoteBean bean) {
        handleRequest((e) -> { ... });
    }
    ...
```
