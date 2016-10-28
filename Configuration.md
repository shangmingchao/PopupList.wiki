You can bind a horizontal popup-menu for a ListView, GridView or any View just need a PopupList.java File and a little code.

You can Use it like this:
```java
        lv_main = (ListView) findViewById(R.id.lv_main);
        mDataAdapter = new ArrayAdapter<String>(this, android.R.layout.simple_expandable_list_item_1, mDataList);
        lv_main.setAdapter(mDataAdapter);

        popupMenuItemList.add(getString(R.string.copy));
        popupMenuItemList.add(getString(R.string.delete));
        popupMenuItemList.add(getString(R.string.share));
        popupMenuItemList.add(getString(R.string.more));
        PopupList popupList = new PopupList();
        popupList.init(this, lv_main, popupMenuItemList, new PopupList.OnPopupListClickListener() {
            @Override
            public void onPopupListClick(View contextView, int contextPosition, int position) {
                Toast.makeText(MainActivity.this, contextPosition + "," + position, Toast.LENGTH_LONG).show();
            }
        });
        popupList.setTextSize(popupList.sp2px(12));
        popupList.setTextPadding(popupList.dp2px(10), popupList.dp2px(5), popupList.dp2px(10), popupList.dp2px(5));
        popupList.setIndicatorView(popupList.getDefaultIndicatorView(popupList.dp2px(16), popupList.dp2px(8), 0xFF444444));
```
more configurations:
* PopupList.setNormalBackgroundColor(int)
* PopupList.setPressedBackgroundColor(int)
* PopupList.setNormalTextColor(int)
* PopupList.setPressedTextColor(int)
* PopupList.setDividerColor(int)
* PopupList.setTextSize(float)
* PopupList.setTextPadding(int, int, int, int)
* PopupList.setTextPaddingLeft(int)
* PopupList.setTextPaddingTop(int)
* PopupList.setTextPaddingRight(int)
* PopupList.setTextPaddingBottom(int)
* PopupList.setBackgroundCornerRadius(int)
* PopupList.setDividerWidth(int)
* PopupList.setDividerHeight(int)