# Watermelon Framework

## Custom Application Usage

### Dir
```
java
└ [packages]
  ...
  └ global
    └ consts
      └ Constants.java
    └ initiator
      └ [Initiators]
  MyApplication
```

## Application init

To initiate the BaseApplication create MyApplication.java in /global.
And the `MyApplication.java` have to implement `initate()` method.
In this method you should add initators into `Initializer`.
The initiator can be `DatabaseInitiator`, `SharedPreferenceInitiator`, `FontInitiator` or any of `Initializable` implementation.
It will be classfied by tag names.

```java
package this.is.my.packages;

import this.is.my.packages.global.consts.Constants;
// ...

public class MyApplication extends BaseApplication {

    public void initiate() {
        Initializer.addInitiator(new MyDatabaseInitiator());
        Initializer.addInitiator(new MySPInitiator());
        Initializer.addInitiator(new MyFontInitiator());
        Initializer.addInitiator(new MyNetworkInitiator());
    }
    
    // ...
    
}
```

```java
// (MyDatabaseInitiator.java)
public class MyDatabaseInitiator extends DatabaseInitiator {

    @Override
    public String getDatabaseName() {
        return Constants.DB_NAME;
    }

    @Override
    public MigrationContainer getMigrationContainer() {
        return new VersionMigration();
    }

    @Override
    public <D extends RoomDatabase> Class<D> getDatabaseClass() {
        return (Class<D>) AppDatabase.class;
    }
}

// (MySPInitiator.java)
public class MySPInitiator extends SharedPreferenceInitiator {

    @Override
    public String getSharedPreferenceName() {
        return Constants.SP_NAME;
    }
}

// (MyFontInitiator.java)
public class MyFontInitiator extends FontInitiator {

    @Override
    public String getFontLocation() {
        return Constants.FONT_LOCATION;
    }
}

// (MyNetworkInitiator.java)
public class MyNetworkInitiator implements Initializable {

    private boolean isInit = false;

    @Override
    public void init(Context context) {
        // Global http settings
        HttpManager.setBaseUrl(API_PROTOCOL + API_SERVER);
        isInit = true;
    }

    @Override
    public boolean isInit() {
        return isInit;
    }

    @Override
    public String getTag() {
        return "NETWORK";
    }
}

```

And use this class in manifest file.

- - -


## Database Usage

### Dir
```
java
└ [packages]
  └ domain
    └ [domain_name]
      └ dao
        └ [daos] // for DAO
      └ domain
        └ [domain_items]
      └ model
        └ [data_source] // for DAO executor
        └ [models] // for DB & SharedPreference
        ...
      ...
    ...
  └ global
    └ db
      └ version
        └ AppDatabase.java // 
        └ VersionMigration.java //
        ...
      ...
    ...
  ...
```

## Database init

To initiate the Room database create AppDatabase.java in /global/db/version. 
And the `MyApplication.java` have to initiate `DatabaseInitiator.java`.

```java
import this.is.my.packages.global.db.version.AppDatabase;

public class MyApplication extends BaseApplication {

    public void initiate() {
        Initializer.addInitiator(new MyDatabaseInitiator());
        // ...
    }
    // ...
}

```


## Database Migration
If your app need migration to the next version. Create `MyMigrationContainer.java` at /global/db/version as the `AppDatabase.java`.
And add the container in BaseApplication.

```java
import this.is.my.packages.global.db.version.MyMigrationContainer;

public class MyDatabaseInitiator extends BaseApplication {
    // ...
    @Override
    public MigrationContainer getMigrationContainer() {
        return new MyMigrationContainer();
    }
}
```

```java
public class MyMigrationContainer extends MigrationContainer {

    private static List<Migration> migrationList = new ArrayList<>();

    private static void init() {
        migrationList.add(MIGRATION_1_2);
    }

    public MyMigrationContainer() {
        init();
    }

    @Override
    public List<Migration> getMigrationList() {
        return this.migrationList;
    }

    static final Migration MIGRATION_1_2 = new Migration(1, 2) {
        @Override
        public void migrate(SupportSQLiteDatabase database) {
            database.execSQL("CREATE TABLE `my_table` (" +
                    "`id` INTEGER, " +
                    "`name` TEXT, " +
                    "`age` INTEGER, " +
                    "PRIMARY KEY(`id`))");
        }
    };
    //...
}
```

## Database CRUD

Add DAOs

```java
@Dao
public interface UserDao extends BaseDao {
    @Query("SELECT * FROM user_table LIMIT 1")
    User getUser();

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    void insertUser(User user);
}
```

and make dao caller

```java
public class LocalUserDataSource implements UserDataSource {

    private final UserDao userDao;

    public LocalUserDataSource(UserDao userDao) {
        this.userDao = userDao;
    }

    @Override
    public void insertOrUpdateUser(User user, DatabaseCallback daoResultCallback) {
        DaoCallback.execute(new DaoCallback() {
            public Domain execute() {
                userDao.insertUser(user);
                return null;
            }

            public void postExecute(Domain d) {
                Message msg = new Message();
                msg.arg1 = INSERT_USER;
                daoResultCallback.callback(msg);
            }
        });
    }

    @Override
    public void getUserInfo(DatabaseCallback daoResultCallback) {
        DaoCallback.execute(new DaoCallback() {
            public Domain execute() {
                return userDao.getUser();
            }

            public void postExecute(Domain d) {
                Message msg = new Message();
                msg.arg1 = GET_USER;
                msg.obj = d;
                daoResultCallback.callback(msg);
            }
        });
    }
}
```

then you can use this way

```java
public class LoginViewModel extends MelonCloneBaseViewModel {
    // ...
    private UserDataSource userDataSource;

    @Override
    protected void init() {
        // ...
        userDataSource = new LocalUserDataSource(((AppDatabase) DBHelper.getInstance().getDB()).userDao());
    }

    public void updateUser(User user) {
        userDataSource.insertOrUpdateUser(user, message -> {
            // TODO LiveData control
        });
    }
}
```

- - -

## Domain tree Usage

### Dir
```
java
└ [packages]
  └ domain
    └ [some domain]
      └ dao
        └ [Room Dao Classes]
      └ domain
        └ [Domain Objects]
      └ model
        └ [data_source] // for DAO executor
        └ [models] // for DB & SharedPreference
      └ view
        └ activity
          └ [Activities extends BaseActivity] // for Activity, Event Emitter
        └ adapter
          └ [List Adapters] // Such as recyclerview adapter or View pager adapter
        └ fragment
          └ [Fragments and Views] // Each fragment have their own Lifecycle. 
      └ viewmodel
        └ [View models extends BaseViewModel] // 
  ...
```

[View] <-> [ViewModel] <--Callback--> [Model(DataSource)] <--Callback--> [Dao] <--Domain--> [RoomDatabase]

## Usage 

### DAO
#### Path
/pacakgePath/domain/[domainName]/dao

#### Desc
This dao class is room DAO.
If you use room database. The MainApplication will initiate RoomDatabase.class. And AppDatabase which your RoomDatabase class will find the DAOs.

The DataSource of Model have some DAO objects. That will call the Room by annotation.

[App init] -> [Room init]


[Model(DataSource)] <-> [Dao] <-> [RoomDatabase]

</br>
- - -
</br>

### Domain
#### Path
/pacakgePath/domain/[domainName]/domain

#### Desc
POJO class
implements `org.watermelon.framework.global.model.domain.Domain`, `androidx.room.Entity`

the Domain is handled by viewModel. 

[ViewModel] <--Callback--> [Model(DataSource)] <--Callback--> [Dao] <--Domain--> [RoomDatabase]

```java
public class SomeDomain implements Domain {
    // Entity init
}
```

</br>
- - -
</br>

### Model
#### Path
/pacakgePath/domain/[domainName]/model

#### Desc
There are 3 types model data model, Repository (implements `org.watermelon.framework.global.model.repository.Repository`) and DataSource

The Repository is HTTP Model. So they are send http messages to the server and callback to viewModel the answers.
The DataSource is Database Model. So it call the local database(SQLite, Room) also callback to viewModel the result of database as well.
The Model is abstracted class. If you need some static datas by files or anything.

</br>
- - -
</br>

### View (Activity)
#### Path
/pacakgePath/domain/[domainName]/view/activity

#### Desc
Mother View class. It sharing its lifecycle and context.
Activity is actual screen (users can see).
It is emmited events (Such as a click, a drag or a pinch etc...) by users.
The View have viewModels and Fragments.

[UserInteraction] <-> [View] <-> [ViewModel]


                             <-> [Fragment, CustumView, Adapter]

#### Code

```java
public class SomeActivity extends BaseActivity {
    
    @Override
    protected void layoutInit() {
        // Layout binding
    }

    @Override
    protected void toolbarInit() {
        // Override if need toolbar
    }

    @Override
    protected void viewInit() {
        // View behavior, state init
    }

    @Override
    protected void viewModelInit() {
        // ViewModel init
    }

    @Override
    protected void listenerInit() {
        // EventListener init
    }
}
```

</br>
- - -
</br>

### View (Adapter)
#### Path
/pacakgePath/domain/[domainName]/view/adapter

#### Desc
Adapter is view but it has own view layout.
Also the layout can be changed without activity control.
The Activity hand over thier viewModels to adapter.
If adapter need data they can use viewModel.

[View] <-> [Adapter] <-> [ViewModel]


                     <-> [Fragment, CustumView]

</br>
- - -
</br>

### View (Fragment)
#### Path
/pacakgePath/domain/[domainName]/view/fragment

#### Desc
Fragment is slice of activity.
It is shown on each layout(or view) by activity.
This has own lifecycle but it exist only inside of activity.

[Activity] <-> [Fragment] <-> [ViewModel]


                          <-> [Adapter]


#### Code

```java
public class SearchMainFragment extends BaseFragment {

    // Views
    RecyclerView newestMusicView;
    NewestMusicAdapter newestMusicAdapter;
    UltraViewPager rankingViewPager;

    // ViewModels
    NewestMusicViewModel newestMusicViewModel;
    RankingViewModel rankingViewModel;

    @Override
    protected View viewContainerInit(LayoutInflater inflater, ViewGroup container) {
        return inflater.inflate(R.layout.some_layout, container, false);
    }

    @Override
    public void setParentViewModel(ViewModel... viewModels) {
        for (ViewModel viewModel : viewModels) {
            // ViewModel init
            if (viewModel instanceof NewestMusicViewModel) {
                newestMusicViewModel = (NewestMusicViewModel) viewModel;
            }
        }
    }

    @Override
    protected void layoutInit(View view) {
        // Layout binding
    }


    @Override
    protected void viewInit() {
        // View behavior, state init
    }

    @Override
    protected void viewModelInit() {
        // ViewModel init
        rankingViewModel = new ViewModelProvider(this).get(RankingViewModel.class);

        newestMusicViewModel.getList().observe(this, list -> {
            // Do something
        });

        rankingViewModel.getList().observe(this, list -> {
            // Do something
        });
    }

    @Override
    protected void listenerInit() {
        // EventListener init
    }
}
```

</br>
- - -
</br>

### ViewModel
#### Path
/pacakgePath/domain/[domainName]/viewmodel

#### Desc
Main buiseness logic will be here.
the View event process. Model calling. Callback control etc.
This ViewModel extends androidx.lifecycle.ViewModel. So it has own lifecycle. Also it can be shared with the other views.

 [View] <-> [ViewModel] <-- Callback --> [Model]


 [View] <->

#### Code

```java
public class LoginViewModel extends BaseViewModel<{Auth object}> {

    // LiveDatas
    private MutableLiveData<AuthState> loginInfoText;

    // models
    private UserRepository userRepository;
    private UserDataSource userDataSource;

    // ...


    @Override
    protected void beforeInit() {
        super.beforeInit();
    }

  
    @Override
    protected void init() {
        loginInfoText = new MutableLiveData<>();
        userDataSource = new UserDataSource()
        userRepository = UserRepository.getInstance();
    }

    // ...
}
```

- - -


## Network

### Dir
```
java
└ [packages]
  └ domain
    └ [some domain]
      └ model
        └ [repositoies]
        ...
  └ utils
    └ network
      └ services
        └ [service]
  ...
```

[ViewModel] <--RepoCallback--> [Model(Repository)] <--Callback--> [HttpManager] <--Retrofit-----------> [network.services.Service]


                                                                                <--HttpUrlConnection--> [Target URL, Method]

## Usage 

### Repository
#### Path
/pacakgePath/domain/[domainName]/model

#### Desc
This http network class.
By HttpManager which is manage http libraries the Repository request http api.
Also the request callback respose data.
If the viewModel who called this repository need response data, call a repoCallbackwith NetworkState.
If you want change http library you should edit the HttpManager to use that you want.

[ViewModel] <-> [Model(Repository)] <-> [HttpManager]

#### Code

```java
public class SomeRepository implements Repository {

    public void getSomeInfo(Some someObject, final RepoCallback<Some> repoCallback) {
        HttpManager.createService(SomeService.class)
            .getSome(someObject.getId())
            .enqueue(new Callback<Some>() {
                @Override
                public void onResponse(@NonNull Call<Some> call, @NonNull Response<Some> response) {
                    if (response.isSuccessful()) {
                        repoCallback.success(response.body());
                    } else {
                        repoCallback.fail(new NetworkState(response.code(), response.message()));
                    }

                    @Override
                    public void onFailure(@NonNull Call<Some> call, @NonNull Throwable t) {
                        repoCallback.fail(new NetworkState(0, t.toString()));
                    }
                }
            });
    }
}
```

</br>
- - -
</br>

### Service
#### Path
/packagePath/utils/network/services

#### Desc
Services are list of api end-points.
If use retrofit it should be interface and describe the retrofit spec.
If use HttpUrlConnection it should explain url, method, headers and the other http spec.

[HttpManager] <-> [network.services.Service]
      ↕
[HTTP Server]

There are two types of Service
1. Retrofit2 Service
2. HttpURLConnection Service


#### Code (Retrofit2)

If you want to use Retrofit services then extend interface `NetworkService`

```java
public interface SampleRetrofitUserService extends NetworkService {
    // ...
    @Headers({
            "Accept: application/json"
    })
    @GET(MUSIC_PRESET+"/{music_id}")
    Call<User> getUser(
            @Path("user_id") String userId
    );
}
```

then you can use it this way

```java
public class UserRepository implements Repository {
    // ...
    public void getUserById(User user, final RepoCallback<Message> repoCallback) {
        HttpManager.createService(SampleRetrofitUserService.class)
                .getUser(user.getUserId())
                .enqueue(new Callback<Message>() {
                    @Override
                    public void onResponse(@NonNull Call<Message> call, @NonNull Response<Message> response) {
                        if (response.isSuccessful()) {
                            repoCallback.success(response.body());
                            return;
                        }
                        repoCallback.fail(new NetworkState(response.code(), response.message()));
                    }

                    @Override
                    public void onFailure(@NonNull Call<Message> call, @NonNull Throwable t) {
                        repoCallback.fail(new NetworkState(0, t.toString()));
                    }
                });
    }
}
```


#### Code (HttpURLConnection)

If you want use HttpURLConnection extends class HttpConnectionServiceImpl

```java
public class SampleHttpUserService extends HttpConnectionServiceImpl {
    // ...
    public HttpSender.Call<User> getUser() {
        getHttpSender().setMethod(HttpConnector.HttpMethod.GET);
        return callback ->
                getHttpSender()
                    .call(connection -> {
                        InputStream is = null;
                        BufferedReader br = null;
                        StringBuilder sb = new StringBuilder();

                        try {
                            connection.setDoOutput(false);

                            if (connection.getResponseCode() != HttpURLConnection.HTTP_OK) {
                                is = connection.getErrorStream();
                            } else {
                                is = connection.getInputStream();
                            }

                            br = new BufferedReader(new InputStreamReader(is, "UTF-8"));

                            String line = null;

                            while ((line = br.readLine()) != null) {
                                sb.append(line);
                            }
                        } catch (UnsupportedEncodingException e) {
                            e.printStackTrace();
                        } catch (IOException e) {
                            e.printStackTrace();
                        } finally {
                            try {
                                if (br != null) br.close();
                                if (is != null) is.close();
                            } catch (IOException e) {
                                e.printStackTrace();
                            }
                        }

                        return User.parse(sb.toString());
                    }, callback);
    }
}
```

then you can use this way.
It same as retrofit but the `getUser()` returns it's own caller and uses own callback.

```java
public class UserRepository implements Repository {
    // ...
    public void getUserById(User user, final RepoCallback<Message> repoCallback) {
        HttpManager.createService(SampleHttpUserService.class)
                .getUser()
                .execute(new HttpSender.Callback<Message>() {
                    @Override
                    public void onResponse(HttpURLConnection response, User user) {
                        repoCallback.success(user);
                    }
                });
    }
}
```

- - -


## Image loader

### Dir
```
java
└ [packages]
  └ domain
    └ [domain_name]
      └ view
        └ activity
          └ [any_activity]
        └ adapter
          └ [any_adapter]
        └ fragment
          └ [any_view]
        ...
      ...
    ...
  ...
```

### Image manage

Just call the GlideImgManager (It can be changed name)

```java
GlideImgManager.getInstance()
    .setImages(this, 
        targetImgView,
        new ImageSource("{URL}", 
            ImageView.ScaleType.CENTER_CROP, 
            ImageSource.SourceType.DRAWABLE));
```

The GlideImgManager and ImageSource declarations

```java
// (GlideImgManager.java)
// ...
public void setImages(Context context, ImageView imageView, ImageSource imageSource) // ...
public void setImages(Context context, ImageView imageView, ImageSource imageSource, boolean placeholderOn) // ...
public void setImages(Context context, ImageView imageView, ImageSource imageSource, int refreshImageId) // ...
public void setImages(Context context, ImageView imageView, ImageSource imageSource, int refreshImageId, boolean placeholderOn) // ...
public void setImages(Context context, ImageView imageView, ImageSource imageSource, int refreshImageId, int placeholderImageId) // ...
```

```java
// (ImageSource.java)
// ...
public ImageSource(Drawable drawable) //...
public ImageSource(Drawable drawable, ScaleType scaleType) //...
public ImageSource(Drawable drawable, ScaleType scaleType, ImageSource.SourceType sourceType) //...
public ImageSource(String url) //...
public ImageSource(String url, ScaleType scaleType) //...
public ImageSource(String url, ScaleType scaleType, ImageSource.SourceType sourceType) //...
```


So you can call any of the functions or constructors it will be work.

- - -


## MusicPlayer Usage

### Dir
```
java
└ [packages]
  └ domain
    └ [domain_name]
      └ viewmodel
        └ [player_view_model] // for Play related view models
        ...
      ...
    ...
  ...
```

### Player init

The player that can be controlled has to implement `Playable` interface.
Also the player can be ExoPlayer(google) or MediaPlayer(Android) and it will called by PlayManager.

The PlayManager is global player that only one.


```java
public class PlayerViewModel extends MyBaseViewModel implements Playable<Music> {
    //...
    @Override
    public void mediaPlay(Context context, Music music, TextureView view) {
        MusicPlayer mediaPlayer 
                = new ExoPlayerWrapper(music.getMusicUrl(), 10f, context);
                // = new MediaPlayerWrapper(music.getMusicUrl(), 10f, context);
        PlayManager.getInstance().setPlayer(mediaPlayer);
        PlayManager.getInstance().startPlayer();
    }

    @Override
    public void mediaStop() {
        PlayManager.getInstance().stopPlayer();
    }

    @Override
    public boolean isPlay() {
        return PlayManager.getInstance().isPlaying();
    }

    @Override
    public long getCurrentPosition() {
        return PlayManager.getInstance().getCurrentPosition();
    }
}
```