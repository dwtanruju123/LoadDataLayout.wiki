In development requirements, it is often necessary to display different layouts (for example):
1. When requesting the server to obtain data through an interface, if there is no 
data in the result returned by the server,At this time, an interface is needed to remind the user that there is no data the user wants.

The network request is a time-consuming operation, which may take too long like the server request. It needs to provide an interface in the data request.
It is used to inform the user that data is being requested. When the user's mobile phone has no network connection, an interface without network connection is 
also needed to remind the user that there is no network status at this time. When he server returns data error,
It also needs to provide an interface to inform users of data errors.

Based on the above requirements, the following functions are provided
1.Provide 4 statuses, loading, empty data, error data. No network users can set the corresponding layout according to the status.

<com.sky.library.CustomLoadDataLayout
        android:id="@+id/load"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:emptyViewLayoutId="@layout/empty_view"
        app:loadingViewLayoutId="@layout/loading_view">

 </com.sky.library.CustomLoadDataLayout>

Developers can flexibly choose the layout they want to set, and remember to wrap the layout in the success status.
2.Provide click event monitoring of all controls in the corresponding status interface, and pass in the control ID.
Give an example:


Button event monitoring in empty data layout:

load.setOnEmptyClickListener(new CustomLoadDataLayout.LoadDataLayoutClick() {
            @Override
            public void onClick(int id, View view) {
                switch (id) {
                    case R.id.bt:
                        Toast.makeText(MainActivity.this, "您点击了空布局中的按钮", Toast.LENGTH_SHORT).show();
                        break;
                }
            }
        }, R.id.bt);

-----------------------------------------------------------------------------------------------------------------------------
一.开发需求中，经常遇到需要显示不同的布局（举例）：
1.当通过一个接口请求服务器获取数据时,如果服务器返回的结果里没有数据,
这时候就需要一个界面提醒用户暂无用户想要的数据 
2.网络请求是耗时操作,可能像服务器请求的时间过长,需要提供一个数据请求中的界面,
用于告知用户正在请求数据,用户手机无网络连接时,也需要一个无网络连接的界面提醒用户此时为无网络状态,当服务器返回数据错误时,
也需要提供一个界面告知用户数据错误

二.正是基于以上需求,提供了以下功能
1.提供4中状态,加载中,空数据,错误数据,无网络  用户可以根据状态设置对应的布局
<com.sky.library.CustomLoadDataLayout
        android:id="@+id/load"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:emptyViewLayoutId="@layout/empty_view"
        app:loadingViewLayoutId="@layout/loading_view">

 </com.sky.library.CustomLoadDataLayout>
开发者可以灵活选择想要设置的布局,记得要包裹成功状态的布局

2.提供对应状态的界面的所有控件的点击事件监听,传入控件id即可
举例:
空数据布局里的按钮事件监听:
 load.setOnEmptyClickListener(new CustomLoadDataLayout.LoadDataLayoutClick() {
            @Override
            public void onClick(int id, View view) {
                switch (id) {
                    case R.id.bt:
                        Toast.makeText(MainActivity.this, "您点击了空布局中的按钮", Toast.LENGTH_SHORT).show();
                        break;
                }
            }
        }, R.id.bt);

3.设置对应的状态:
load.setStatus(CustomLoadDataLayout.EMPTY);


使用方法:
allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}

dependencies {
	        implementation 'com.github.dwtanruju123:LoadDataLayout:1.0.1'
	}
