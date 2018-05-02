点击事件的分发，其实就是MotionEvent的事件分发.

### 1.dispatchTouchEvent
    
    事件的分发。如果该事件能够传递到当前View，该事件一定会被调用，返回结果收当前view 的onTouchEvent和和下级view的dispatchTouchEvent

    的影响。表示是否消耗当前事件。

### 2.onInterceptTouchEvent

    事件的拦截。在上述方法内部调用，如果当前view拦截了该事件，那么在同一个事件序列中不会再调用该方法。

### 3.onTouchEvent
   
    在dispatchTouchEvent方法中调用。用来处理点击事件。返回结果用来表示是否消费了当前事件，如果不消耗，那么在同一个事件序列中，当前
  
    view无法再次接收到事件

### 三者之间的关系：

	public boolean dispatchTouchEvent(MotionEvent event) {
		boolean consum = false;
		if(onInterceptTouchEvent(event)){
			consum = onTouchEvent(event);
		}else{
			consum = child.dispatchTouchEvent(event);
		}
		return consum;
	}

### 4、onTouchListener、onTouchEvent和onClickListener的调用优先级：
    如果给当前View设置了onTouchListener，onTouchListener的onTouch会被调用，事件如何处理需要先看onTouch方法。如果返回结果为false，
    才会调用onTouchEvent方法。如果返回结果为true，就不会在调用onTouchEvent方法了。
    在onTouchEvent方法中，如果设置了onClickListener方法，那么onClickListener中的onclick会被调用。
    onClickListener的优先级最低，处于事件传递的尾端。

### 5.事件调用顺序
    Activity---Window-----View
    如果其中一个view的onTouchEvent的返回结果为false，那么他的父View的onTouchEvent将会被调用，以此类推，如果所有的view都不处理，那
    么最后会调用Activity的onTouchEvent
### 6.事件传递机制的结论
    1.一个事件序列只能由一个view进行处理，不能同时交给两个view
    2.一个view一旦决定拦截某个事件，那么系统会把该事件序列都交给它处理，就不会每次都调用onInterceptTouchEvent
    3.如果当前view不消耗除了ACTION_DOWN以外的其他事件，那么当前点击事件会消失。它的父view的onTouchEvent不会被调用，当前view 可以持
     续地接收到后续的事件，最终这些消失的点击事件会交给Activity进行处理
