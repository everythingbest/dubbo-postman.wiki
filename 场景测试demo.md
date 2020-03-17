//可以直接复制下面的内容到编辑区，然后修改相应的名称，就可以运行了，这个编辑区就是一个运行js的容器，任何js都可以运行，可以快速测试。

//全局变量1:reqs代表请求数组,reqs[0]代表第一个请求
//全局变量2:rst代表结果变量map

//全局方法1:获取第一个请求的orderDTO.tradeDtoList属性:
//var result = getProp(reqs[0],"orderDTO.tradeDtoList")
//if(result !== false){//表示获取成功
// rst.put("result",result);
//}

//全局方法2:设置请求的属性值orderDTO.orderId 为123
//var isOk = setProp(reqs[0],"orderDTO.orderId",123);
//if(isOk === true){//表示设置成功
// rst.put("设置成功",isOk);
//}else{
// 设置失败,这时不用进行后面的请求了,没有意义
//}

//全局方法3:发送请求,得到返回值对象
//var responseObj = send(reqs[0]);//如果请求失败，返回的时错误描述内容
//rst.put("responseObj",responseObj);