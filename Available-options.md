## Any View

| Name | Type | Example |
| :-------------: | :-----------: | ----------- |
| `layout_width` | dimen | ```{"name":"layout_width", "type":"dimen", "value":"match_parent"}``` <br/> ```{"name":"layout_width", "type":"dimen", "value":"250dp"}``` <br/> ```{"name":"layout_width", "type":"dimen", "value":"90%"}```|
| `layout_height` | dimen | ```{"name":"layout_width", "type":"dimen", "value":"50dp"}``` |
| `id` | ref | ```{"name":"id", "type":"ref", "value":"closeBtn"}``` |
| `padding_left` <br/> `padding_right` <br/> `padding_top` <br/> `padding_bottom` <br/> `padding` | dimen | ```{"name":"padding", "type":"dimen", "value":"8dp"}``` |
| `layout_marginLeft` <br/> `layout_marginRight` <br/> `layout_marginTop` <br/> `layout_marginBottom` <br/> `layout_margin` | dimen | ```{"name":"layout_margin", "type":"dimen", "value":"16dp"}``` |
| `background` | color | ```{"name":"background", "type":"color", "value":"#00FF00"}``` |
| ` ` | ref | ```{"name":"background", "type":"ref", "value":"drawable_name_in_res_folder"}``` |
| ` ` | base64 | ```{"name":"background", "type":"base64", "value":"BASE64_ENCODE_OF_PNG_IMAGE"}``` |
| ` ` | drawable | ```{"name":"background", "type":"drawable", "value": {"CORNER": "10dp|10dp|10dp|10dp|10dp|10dp|10dp|10dp", "STROKECOLOR": "#c3c4c8", "STROKESIZE": "2dp", "COLOR": "#FFFFFF" }}``` |
| `enabled` | boolean | ```{"name":"enabled", "type":"boolean", "value":"true"}``` |
| `selected` | boolean | ```{"name":"selected", "type":"boolean", "value":"t"}``` |
| `clickable` | boolean | ```{"name":"clickable", "type":"boolean", "value":"0"}``` |
| `wvaction` | json | ```{"name": "wvaction", "type": "json", "value": {"action_type" : "string", "value":"javascript:testEcho(Hello World!)" }}``` |
| ` ` | json | ```{"name": "wvaction", "type": "json", "value": {"action_type" : "store", "value":"keyname" }}``` |


## Text View
| Name | Type | Example |
| :-------------: | :-----------: | ----------- |
| `text` | string | ```{"name":"id", "type":"string", "value":"Hello World!"}``` |
| `text` | ref | ```{"name":"id", "type":"ref", "value":"string_id_from_res_string.xml"}``` |
| `textColor` | color | ```{"name":"textColor", "type":"color", "value":"0xFF00FF00"}``` |
| `textSize` | dimen | ```{"name":"textSize", "type":"textSize", "value":"13sp"}``` |
| `textStyle` | integer | ```{"name":"textStyle", "type":"integer", "value":"1"}``` <br/> Value are Constants in [Typeface](http://developer.android.com/reference/android/graphics/Typeface.html) <br/> <ul><li>0: normal</li><li>1: bold</li><li>2: italics</li><li>3: bold+italics</li></ul> |
| `ellipsize` | string | ```{"name":"ellipsize", "type":"string", "value":"MIDDLE"}``` <br/> Enum Value from [TextUtils.TruncateAt](http://developer.android.com/reference/android/text/TextUtils.TruncateAt.html) |
| `maxLines` | integer | ```{"name":"maxLines", "type":"integer", "value":"3"}``` |
| `gravity` | integer | ```{"name":"gravity", "type":"integer", "value":"16"}``` <br/> Values from [Gravity](http://developer.android.com/reference/android/view/Gravity.html) eg 16 for CENTER_VERTICAL |
| ` ` | string | ```{"name":"gravity", "type":"string", "value":"CENTER_VERTICAL"}``` <br/> Constants name from [Gravity](http://developer.android.com/reference/android/view/Gravity.html) |
| `drawableTop` <br/> `drawableBottom` <br/> `drawableLeft` <br/> `drawableRight` | dimen | ```{"name":"drawableTop", "type":"base64", "value":"Base64EncodedImage"}``` |

## Image View
| Name | Type | Example |
| :-------------: | :-----------: | ----------- |
| `src` | ref | ```{"name":"src", "type":"ref", "value":"drawadle_name_from_res"}``` |
| ` ` | base64 | ```{"name":"src", "type":"base64", "value":"Base64EncodedImage"}``` |
| `scaletype` | string | ```{"name":"scaletype", "type":"string", "value":"CENTER_CROP"}``` <br/> Enum Value from [ImageView.ScaleType](http://developer.android.com/reference/android/widget/ImageView.ScaleType.html) |
| `adjustviewbounds` | boolean | ```{"name":"adjustviewbounds", "type":"boolean", "value":"f"}``` |

## ViewGroup (LinearLayout / RelativeLayout)
| Name | Type | Example |
| :-------------: | :-----------: | ----------- |
|`layout_above`<br/>`layout_alignBaseline`<br/>`layout_alignBottom`<br/>`layout_alignEnd`<br/>`layout_alignLeft`<br/>`layout_alignRight`<br/>`layout_alignStart`<br/>`layout_alignTop`<br/>`layout_below`<br/>`layout_toEndof`<br/>`layout_toLeftof`<br/>`layout_toRightof`<br/>`layout_toStartof` | ref | ```{"name":"layout_below", "type":"ref", "value":"idOfOtherViewInSameReativeLayout"}``` |
|`layout_alignParentBottom`<br/>`layout_alignParentEnd`<br/>`layout_alignParentLeft`<br/>`layout_alignParentRight`<br/>`layout_alignParentStart`<br/>`layout_alignParentTop`<br/>`layout_alignWithParentIfMissing`<br/>`layout_centeHorizontal`<br/>`layout_centerInParent`<br/>`layout_centerVertical` | boolean | ```{"name":"layout_alignParentBottom", "type":"boolean", "value":"true"}``` |
| `layout_gravity` | integer | ```{"name":"layout_gravity", "type":"integer", "value":"16"}``` <br/> Values from [Gravity](http://developer.android.com/reference/android/view/Gravity.html) eg 16 for CENTER_VERTICAL |
| ` ` | string | ```{"name":"layout_gravity", "type":"string", "value":"CENTER_VERTICAL"}``` <br/> Constants name from [Gravity](http://developer.android.com/reference/android/view/Gravity.html) |
| `orientation` | integer | ```{"name":"orientation", "type":"integer", "value":"0"}``` <br> <ul><li>0 : horizontal</li><li>1 : vertical</li></ul> |
| ` ` | string | ```{"name":"orientation", "type":"string", "value":"HORIZONTAL"}``` <br> value : `"HORIZONTAL"` \| `"VERTICAL"` |

## Generic (experimental)
| Name | Type | Example |
| :-------------: | :-----------: | ----------- |
| Function | json | ```{ "name": "function", "type": "json", "value": { "function":"setMax", "args":[ {"primitive":"Integer" , "value":"10"} ] } }``` <br/> to call setMax function with argument 10 of the new created View (eg seekBar.setMax(10) if the property belongs to widget "SeekBar")