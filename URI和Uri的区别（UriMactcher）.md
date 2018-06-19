Uri:通用资源标志符

URI一般由三部分组成：

访问资源的命名机制。 

存放资源的主机名。 

资源自身的名称，由路径表示。 

Android的Uri由以下三部分组成： "content://"、数据的路径、标示ID(可选)

举些例子，如： 

所有联系人的Uri： content://contacts/people

某个联系人的Uri: content://contacts/people/5

所有图片Uri: content://media/external

某个图片的Uri：content://media/external/images/media/4

我们很经常需要解析Uri，并从Uri中获取数据。

Android系统提供了两个用于操作Uri的工具类，分别为UriMatcher 和ContentUris 。

虽然这两类不是非常重要，但是掌握它们的使用，会便于我们的开发工作。

下面就一起看一下这两个类的作用

### 1/UriMatcher 类主要用于匹配Uri.
第一步，初始化

UriMatcher matcher = new UriMatcher(UriMatcher.NO_MATCH);

第二步注册需要的Uri:

matcher.addURI("com.yfz.Lesson", "people", PEOPLE);
matcher.addURI("com.yfz.Lesson", "person/#", PEOPLE_ID);

第三部，与已经注册的Uri进行匹配:

Uri uri = Uri.parse("content://" + "com.yfz.Lesson" + "/people");
int match = matcher.match(uri);
       switch (match)
       {
           case PEOPLE:
               return "vnd.android.cursor.dir/people";
           case PEOPLE_ID:
               return "vnd.android.cursor.item/people";
           default:
               return null;
       }

### 2/ContentUris
ContentUris 类用于获取Uri路径后面的ID部分

1)为路径加上ID: withAppendedId(uri, id)

比如有这样一个Uri

Uri uri = Uri.parse("content://com.yfz.Lesson/people")

通过withAppendedId方法，为该Uri加上ID

Uri resultUri = ContentUris.withAppendedId(uri, 10);

最后resultUri为: content://com.yfz.Lesson/people/10

---从路径中获取ID: parseId(uri)

Uri uri = Uri.parse("content://com.yfz.Lesson/people/10")
long personid = ContentUris.parseId(uri);










