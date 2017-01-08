
### CommonRecyclerAdapter 相关接口


```
/**
 * 更新
 */
public void notifychange() 
```

```
/**
 * 删除
 * 注意，如果是XRecyclerView，注意刷新和头部view的位置
 */
public void remove(int position)
```

```
/**
 * 增加
 */
public void add(RecyclerBaseModel clerBaseModel, int position) 
```

```
/**
 * 往后添加数据
 */
public synchronized void istData(List<RecyclerBaseModel> data)
```

```
/**
 * 设置新数据
 */
public void setListData(List<RecyclerBaseModel> )
```

```
/**
 * 获取列表数据
 */
public List<RecyclerBaseModel> getDataList()
```

```
/**
 * 是否支持加载更多
 */
public void setNeedLoadMore(boolean isLoadMore) 
```

```
/**
 * 加载更多的状态
 */
public void setLoadMoreState(int loadMoreState) 
```

```
/**
 * 设置点击
 */
public void nItemClickListener(OnItemClickListener listener) 
```

```
/**
 * 设置长按
 */
public void nItemLongClickListener(OnItemLongClickListener listener) 
```

```
/**
 * 是否显示空数据页面
 */
public boolean isShowNoData()

/**
 * 是否显示空数据页面
 */
public void setShowNoData(boolean showNoData)
```

```
public RecyclerBaseModel getNoDataModel()

/**
 * 是否显示空数据model
 */
public void setNoDataModel(RecyclerBaseModel taModel)
```

```
public int getNoDataLayoutId()
/**
 * 是否显示空数据页面布局
 */
public void setNoDataLayoutId(int noDataLayoutId)
```

```
public int getLastPosition()

/**
 * 最后一个的位置
 */
public void setLastPosition(int lastPosition) 
```

```
public boolean isNeedAnimation()

/**
 * 是否需要动画
 */
public void setNeedAnimation(boolean needAnimation)
```

```
/**
 * 加载更多的样式配置
 */
public void setLoadMoreModel(LoadMoreModel MoreModel)
```