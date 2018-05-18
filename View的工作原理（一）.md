MeasureSpec:测量规格，很大程度上决定了一个view 的规格尺寸，同是还收父容器的影响。

父容器影响MeasureSpec的创建过程，系统会将View的LayoutParam根据父容器所施加的规则转换成对应的MeasureSpec,然后再根据这个measureSpec来测量出View的宽和高

这里只是测量的宽和高，并不是最终的宽和高

MeasureSpec 代表32位int值，前两位代表SpecMode，后30位代表SpecSize

SpecMode：
1、UNSPECIFIED：父容器不对View有任何的限制，要多大有多大，一般用于系统内部
2、EXACTLY：父容器已经检测出View所需要的精确地大小，这时候View的最终大小就是SpecSize,View对应LayoutParam是match_parent和固定值
3.AT_MOST：父容器给定一个具体的SpecSize，view的大小不能够超过这个值，具体是多大看View的具体实现，View对应的LayoutParam是wrap_content


protected void measureChildWithMargins(View child,
            int parentWidthMeasureSpec, int widthUsed,
            int parentHeightMeasureSpec, int heightUsed) {
        final MarginLayoutParams lp = (MarginLayoutParams) child.getLayoutParams();

        final int childWidthMeasureSpec = getChildMeasureSpec(parentWidthMeasureSpec,
                mPaddingLeft + mPaddingRight + lp.leftMargin + lp.rightMargin
                        + widthUsed, lp.width);
        final int childHeightMeasureSpec = getChildMeasureSpec(parentHeightMeasureSpec,
                mPaddingTop + mPaddingBottom + lp.topMargin + lp.bottomMargin
                        + heightUsed, lp.height);

        child.measure(childWidthMeasureSpec, childHeightMeasureSpec);
}
子View 的MeasureSpec的创建与父View 的MeasureSpec和子View 的Layoutparams有关，此外还与子View 的padding和margins有关

getChildMeasureSpec
 public static int getChildMeasureSpec(int spec, int padding, int childDimension)
 1、当子View为精确大小时，无论父View是什么MeasureSpec，子View的SpecMode=EXACTLY，SpecSize=Layoutparams中的大小
 2、当子View是match_parent时，
	父View是EXACTLY模式，则子View的SpecMode=EXACTLY，SpecSize<=父容器的最大尺寸
	父View是AT_MOST模式，则子View的SpecMode=AT_MOST，SpecSize<=父容器的最大尺寸
3、当子View是wrap_content时,无论父View是什么MeasureSpec, 则子View的SpecMode=AT_MOST，SpecSize<=父容器的最大尺寸
注：父容器的最大尺寸：指减去padding值的