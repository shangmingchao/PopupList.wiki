You can bind a horizontal popup-menu for a ListView, GridView or any View just only need a PopupList.java File and a little code.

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
* popupList.setNormalBackgroundColor(int)
* popupList.setPressedBackgroundColor(int)
* popupList.setNormalTextColor(int)
* popupList.setPressedTextColor(int)
* popupList.setDividerColor(int)
* popupList.setTextSize(float)
* popupList.setTextPadding(int, int, int, int)
* popupList.setTextPaddingLeft(int)
* popupList.setTextPaddingTop(int)
* popupList.setTextPaddingRight(int)
* popupList.setTextPaddingBottom(int)
* popupList.setBackgroundCornerRadius(int)
* popupList.setDividerWidth(int)
* popupList.setDividerHeight(int)