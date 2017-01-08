## 欢迎使用

### 简介
项目拥有一个通用的RecyclerAdapter，支持一个列表多种Item类型，让你无需维护和编写任何Adapter代码，参考项目配置逻辑，你可以快速集成拥有点击，动画，自定义刷新，自定义上拉，自定义空页面显示等多种配置模式的RecyclerView效果。

高复用，你只需要编写维护Holder代码，通过Model来管理你的Holder显示，一个Holder可处理多种布局，存在多个RecyclerView逻辑里。

### 一、简单的使用

#### 1、关键类介绍

* **CommonRecyclerManager** ：用于绑定RecyclerBaseModel的layoutId和Recycler的Holder类名。

* **RecyclerBaseHolder** ：框架基础Holder，必须继承这个Holder，实现你的需求。

* **CommonRecyclerAdapter** ：通用的适配器，一个Adapter，适配你所有的RecyclerView。

* **RecyclerBaseModel** ：数据model的基类，必须继承它，不离不弃，为它设置layoutId。

#### 2、使用配置与流程

（1）、创建数据model，继承 RecyclerBaseModel。 

```
//继承RecyclerBaseModel实现你需要的数据类型
public class TextModel extends RecyclerBaseModel {
    private String text = "";

    public String getText() {
        return text;
    }

    public void setText(String text) {
        this.text = text;
    }
}

```

（2）、创建你的RecyclerView的Holder，继承 RecyclerBaseHolder，它将是你以后维护的逻辑。 

```

//实现的hodler继承RecyclerBaseHolder，重载下面方式实现你的需求
public class TextHolder extends RecyclerBaseHolder {

    //布局id，一般我习惯吧这个Holder需要处理的id都写在这里，方便管理
    public final static int ID = R.layout.text_item;
    
    @BindView(R.id.item_text)
    TextView itemText;

    public TextHolder(Context context, View v) {
        super(context, v);
    }

    //view创建好了
    @Override
    public void createView(View v) {
        ButterKnife.bind(this, v);
    }

    //view创建好了，更具数据处理逻辑
    @Override
    public void onBind(RecyclerBaseModel model, int position) {
        //转化为你的model
        TextModel textModel = (TextModel) (model);
        itemText.setText(textModel.getText());
    }

    //不需要可以不写
    @Override
    public AnimatorSet getAnimator(View view) {
        //实现你的动画
        return null;
    }
}
```

（3）、利用 CommonRecyclerManager 将上面的Holder和Model的R.layout.xxx，这样在后面CommonRecyclerAdapter 用它通过数据Model的layoutId找到对应的Holder并创建它。

```
//将布局的ID和holder类型关联
commonRecyclerManager.addType(TextHolder.ID, TextHolder.class.getName());
```

（4）将上面的Model数据List和CommonRecyclerManager设置到CommonRecyclerAdapter。

```
//用数据和manager创建
adapteradapter = new CommonRecyclerAdapter(this, commonRecyclerManager, datas);

//将Adapter设置给RecyclerView
```


### 二、各种使用场景描述

#### 1、普通列表

利用管理器绑定layoutId和hodler，将含有layoutId的model列表和管理器生成adaper。

```
//绑定LayoutId和Holder，这个LayoutId也要设置到model里
CommonRecyclerManager commonRecyclerManager = new cyclerManager();
commonRecyclerManager.addType(ImageHolder.ID, der.class.getName());
commonRecyclerManager.addType(TextHolder.ID, er.class.getName());

//设置空页面的
commonRecyclerManager.addType(EmptyHolder.ID, der.class.getName());

//生成通用Adapter
adapter = new CommonRecyclerAdapter(this, cyclerManager, datas);

recycler.setLayoutManager(new youtManager(this));
recycler.addItemDecoration(new temDecoration(dip2px(this, 10), temDecoration.LIST));

//将adapter设置给Recycler
recycler.setAdapter(adapter);

//后面你只需要维护你的Holder逻辑就好，要什么类型，就添加什么Holder。
```

#### 2、普通列表 + 系统下拉 + Adapter上拉

通过Adapter简单实现加载更多，只需要打开setNeedLoadMore(true)即可。

通过setLoadMoreModel(LoadMoreModel loadMoreModel)接口还可以配置上拉效果。

```
//需要加载更多
adapter.setNeedLoadMore(true);

//通过库里的ScrollListener实现加载更多接口
recycler.addOnScrollListener(new ScrollListener() {
    @Override
    public void onLoadMore() {
    }

    @Override
    public void onScrolled(int firstPosition) {
    }
});

//SwipeRefreshLayout实现下拉刷新
refresh.setOnRefreshListener(new reshLayout.OnRefreshListener() {
    @Override
    public void onRefresh() {
    }
});
```

#### 3、使用XRecyclerView的上下拉刷新

可简单设置来自定义loading样式，样式可选类型在 ProgressStyle 这个类里。

```
//自定义上拉loading样式
xRecycler.setLoadingMoreProgressStyle(ProgressStyle.BallClipRotatePulse);

//自定义下拉loading样式
xRecycler.setRefreshProgressStyle(ProgressStyle.BallScaleRippleMultiple);

//监听回调
xRecycler.setLoadingListener(new rView.LoadingListener() {
    @Override
    public void onRefresh() {
    }

    @Override
    public void onLoadMore() {
    }
});
```

#### 4、使用XRecyclerView的自定义上下拉

其中：

* CustomRefreshHeader继承了BaseRefreshHeader。

* CustomLoadMoreFooter继承了BaseLoadMoreFooter。

参考继承逻辑，你可以实现任意的上下拉刷新效果。

```
//设置自定义下拉效果逻辑
xRecycler.setRefreshHeader(new CustomRefreshHeader(this));

//设置自定义上拉效果逻辑
xRecycler.setFootView(new CustomLoadMoreFooter(this));
```

#### 更多使用请看DEMO，接口文档请看右侧选择栏。

### 三、注意事项
1、混淆的时候主要不能混淆了Holder类。

2、上拉与下拉请求网络数据时，记得加锁避免数据更新冲突。详情可参考Demo。

3、Adapter中的上拉不要和XRecycler的上拉一起使用，两个上拉互斥存在。