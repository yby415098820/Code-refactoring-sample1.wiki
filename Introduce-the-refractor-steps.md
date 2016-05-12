Welcome to the Code-refactoring-sample1 wiki!

My code design is just common, nothing to boast.However this git code is show how to refract easily and safety.Then coders will have much more courage to refract.

goal: 
* designer can update the opening time,the activity config much more easily than before.
* programmers can add another or update one activity in 10 minutes , now it needs to modify many places in many files,  the socking code!
* make code more abstractly and clearly.and make config more flexible.


`client`

**1. add the origin file.**

ActivityLayer.ts
ActivityUtil.ts
Util.ts

**2.for safe, do not delete the over detailed codes, replace them by codes which can refactor, and test**
(将过于具体的代码,先不删除,先用便于重构的代码替换掉, 为了安全)
ActivityLayer.ts

**3. based on the easy refract code, do the delete and iterator! and drag the details to the config file, and test**

`server`

**4.move the instance create from ActivityLayer, to the config of ActivityUtil.ts by call function**

at last, the activityLayer reduce from 374lines to 110 lines, the config in is 80 lines
class ActivityUtil {
enum ActivityType {

    // 活动页面中的活动
    LIFE_CARD = 1,                      // 终生月卡; todo delete
    CAT_GO = 2,                            // 招财猫; d
    BLACK_MARKET = 3,                       // 黑市; d
    .....
    public static config = [
        {
            arrName : "fruit",
            arrBarName : "水果机",
            type : ActivityType.FRUIT,
            getInstance :function(){
                return new uiskins.ActivityFruit();
            },

        },           
        {
            arrName : "newbag",
            arrBarName : "首充奖励",
            type : ActivityType.NEWGIFT,
            getInstance :function(){
                return new uiskins.ActivityNewBagGroup();
            },

        },
     ....




**5. move the configs from client to server**

the designers said that they want to implement the one activity template, many activity instances. For example , A,B activitys are same code(class), but the details are different. So the server will send the client array of activitys config, then the client create the activitys configs.








