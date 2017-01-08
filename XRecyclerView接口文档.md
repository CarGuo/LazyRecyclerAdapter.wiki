### XRecyclerView相关接口

```
/**
 * 添加头部list
 */
public void addHeaderView(View view)
```

```
/**
 * 上拉加载更多完成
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
 * 设置刷新的view
 */
public void setRefreshHeader(BaseRefreshHeader eshHeader)
```

```
/**
 * 设置上拉加载更多view
 */
public void setFootView(BaseLoadMoreFooter View)
```

```
/**
 * 是否使能下拉刷新
 */
public void setPullRefreshEnabled(boolean enabled)
```

```
/**
 * 是否使能上拉加载更多
 */
public void setLoadingMoreEnabled(boolean enabled) 
```

```
/**
 * 刷新loading的样式
 */
public void setRefreshProgressStyle(int style)
```

```
/**
 * 加载更多的loading样式
 */
public void setLoadingMoreProgressStyle(int style)
```

```
/**
 * 下拉刷新loading的图标
 */
public void setArrowImageView(int resId)
```

```
/**
 * 没有数据的时候空view
 */
public void setEmptyView(View emptyView) 
```


```
/**
 * 刷新与加载更多的监听回调
 */
public void setLoadingListener(LoadingListener ener)
```

```
/**
 * 滚动监听
 */
public void ddOnScrollListener(RecyclerView.OnScrollListener rollListener)
```
