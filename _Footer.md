制作一个简易计算器（计算两个数的加减乘除, 带可手动输入数字和运算符）

	function btnClick(){
				var a = document.getElementById("txt1");
				var p = document.getElementById("txt2");
				var b = document.getElementById("txt3");
				var result = document.getElementById("result");
				
				var aValue = a.value - 0; //第一个数字
				var pValue = p.value; //操作符
				var bValue = b.value - 0; //第二个数字
				
				//调用上面写好的func2函数进行四则运算
				var ret = func2(aValue, bValue, pValue);
				result.innerHTML = ret;
				
				
				//value: 输入框的value属性值
				//innerHTML: 获取的是节点中间的内容
			}
			