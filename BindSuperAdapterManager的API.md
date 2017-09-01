```
    /**
     * 绑定加载更多模块显示
     *
     * @param modelClass  数据实体类名，一个model可以对用多个布局和Holder
     * @param layoutId    布局id，一个manager中，一个id只能对应一个holder。
     * @param holderClass holder类名，一个manager中，一个holder只能对应一个id。
     */
    public T bind(Class modelClass, int layoutId, Class<? extends BindRecyclerBaseHolder> holderClass)

```

```
    /**
     * 绑定空数据显示
     *
     * @param noDataModel 数据实体
     * @param layoutId    布局id
     * @param holderClass holder类名
     */
    public T bindEmpty(Object noDataModel, int layoutId, Class<? extends BindRecyclerBaseHolder> holderClass) 
```

```
    /**
     * 一个model对应多种Holder的数据的筛选回调
     * 不设置默认使用最后一个
     */
    public T bingChooseListener(OnBindDataChooseListener listener)
```

```
    /**
     * 设置点击
     */
    public T setOnItemClickListener(OnItemClickListener listener)
```

```
    /**
     * 设置长按
     */
    public T setOnItemLongClickListener(OnItemLongClickListener listener) 
```

```
    /**
     * 设置是否需要动画
     */
    public T setNeedAnimation(boolean needAnimation)
```



```
    /**
     * 加载更多完成
     */
    public void loadMoreComplete() 
```

```
    /**
     * 是否没有更多数据
     *
     * @param noMore 上拉是否已经没有更多数据了
     */
    public void setNoMore(boolean noMore) 
```

```
    /**
     * 重置上下拉
     */
    public void reset()

```

```
    /**
     * 是否正在刷新
     */
    public void setRefreshing(boolean refreshing)

```

```
    /**
     * 刷新结束
     */
    public void refreshComplete() 

```

```
    /**
     * 添加头部list
     */
    public BindSuperAdapterManager addHeaderView(View view) 
```

```
    /**
     * 设置刷新的view
     */
    public BindSuperAdapterManager setRefreshHeader(BaseRefreshHeader refreshHeader) 

```

```
    /**
     * 设置加载更多view
     */
    public BindSuperAdapterManager setFootView(BaseLoadMoreFooter footView)

```

```

    public BindSuperAdapterManager setPullRefreshEnabled(boolean enabled)

```


```

    public BindSuperAdapterManager setLoadingMoreEnabled(boolean enabled) 

```

```

    public BindSuperAdapterManager setLoadingMoreEmptyEnabled(boolean enabled) 

```

```
    /**
     * 刷新loading的样式
     */
    public BindSuperAdapterManager setRefreshProgressStyle(int style)

```

```
    /**
     * 加载更多的loading样式
     */
    public BindSuperAdapterManager setLoadingMoreProgressStyle(int style)

```

```

    /**
     * 下拉刷新loading的图标
     */
    public BindSuperAdapterManager setArrowImageView(int resId)
```

```
    /**
     * 刷新与加载更多的监听回调
     */
    public BindSuperAdapterManager setLoadingListener(OnLoadingListener listener)
```

```
    /**
     * 滚动监听
     */
    public BindSuperAdapterManager setAddOnScrollListener(RecyclerView.OnScrollListener onScrollListener)
```