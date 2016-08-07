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
    ImageView indicator = new ImageView(this);
    indicator.setImageResource(R.drawable.popuplist_default_arrow);
    popupList.setIndicatorView(indicator);
    popupList.setIndicatorSize(dp2px(16), dp2px(8));
```
more configurations:
* popupList.setIndicatorView(View);
* popupList.setIndicatorSize(int, int);
* popupList.setNormalTextColor(int);
* popupList.setPressedTextColor(int);
* popupList.setTextSizePixel(float);
* popupList.setNormalBackgroundColor(int);
* popupList.setPressedBackgroundColor(int);
* popupList.setBackgroundCornerRadiusPixel(int);
* popupList.setDividerColor(int);
* popupList.setDividerWidthPixel(int);
* popupList.setDividerHeightPixel(int);
