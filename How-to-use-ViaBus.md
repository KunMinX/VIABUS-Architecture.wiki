**0. Add the following dependencies in module build.gradle**.
```java
implementation "com.kunminx.viabus:viabus-architecture:0.4.1"
```

**1. Define the interface for sending requests**.

The interface must be inherited from IRequest, such as:
```java
public interface INoteRequest extends IRequest{

    void queryList();

    void insert(NoteBean bean);

    ...
}
```

**2. Bus is defined to support access to request interfaces**.

Bus must be inherited from BaseBus, such as:
```java
public class NoteBus extends BaseBus {

    public static INoteRequest note() {
        return (INoteRequest) getRequest(INoteRequest.class);
    }

    ...
}
```

![image](https://github.com/KunMinX/android-viabus-architecture/blob/master/images/viabus_ui_business.png)


**3. Register UI as a response recipient**.

In UI, data requests are sent through bus. And in onResult, the UI logic is processed according to the response code.
```java
public class NoteListFragment extends Fragment implements IResponse {

    @Override
    public void onCreate(@Nullable Bundle savedInstanceState) {
        ...
        NoteBus.registerResponseObserver(this);
    }

    @Override
    public void onViewCreated(View view, @Nullable Bundle savedInstanceState) {
        ...
	NoteBus.note().queryList();
    }

    @Override 
    public void onResult(Result testResult) {

        String resultCode = (String) testResult.getResultCode();

        switch (resultCode) {
            case NoteResultCode.QUERY_LIST:
                if (testResult.getResultObject() != null) {
                    mAdapter.setList((List<NoteBean>) testResult.getResultObject());
                    mAdapter.notifyDataSetChanged();
                }
                break;
            case NoteResultCode.INSERTED:
            ...
        }
    }

    @Override
    public void onDestroy() {
        ...
        NoteBus.unregisterResponseObserver(this);
    }
}

```

**4. In the module management class, business is registered as request handler**.
```java
public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        NoteBusiness noteBusiness = new NoteBusiness();
        noteBusiness.init(getApplicationContext());
        NoteBus.registerRequestHandler(noteBusiness);
        ...
    }
}
```

**5. Asynchronously process various requests in business**.

The progress message can be sent during the period, and finally the result data can be returned. Business must be inherited from BaseBusiness.
```java
public class NoteBusiness extends BaseBusiness<NoteBus> implements INoteRequest {

    @Override
    public void queryList() {
        handleRequest((e) -> {
            List<NoteBean> list = mDataBase.getList(null, null);
	    ... 
	    sendMessage(e, new Result(NoteResultCode.PROGRESS, bean.getId()));
	    ... 
            return new Result(NoteResultCode.QUERY_LIST, list); 
        });
    }

    @Override
    public void insert(NoteBean bean) {
        handleRequest((e) -> { ... });
    }
    ...
}
```
