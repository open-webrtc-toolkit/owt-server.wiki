In video conference, there is a common scenario: When entering room, a mixed stream of all the participants will display and then you double click on one participant in the mixed stream and hope to see this specified stream in a large scale. We will introduce how to implement this scenario in OWT in this article.

### 1. Mixed stream view layout
#### 1.1 How to set mixed stream view layout
You can set mixed stream view layout in https://serverip:3300/console or use restful API to customize the view layout, please refer to [restful API doc](https://software.intel.com/sites/products/documentation/webrtc/restapi/) and [customized video layout](https://software.intel.com/sites/products/documentation/webrtc/conference/#Conferencesection3_5_1) for more information.
#### 1.2 How to get mixed stream view layout



Assume that ```mixVideo``` is the div element id for the remote mixed stream video in the web page.

