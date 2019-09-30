ES6中支持使用变量作为对象的属性，就是把变量用中括号套起来`[inputName]: inputValue`，
```js
// 输入框改变
	onInputChange(e){
		let inputName = e.target.name, inputValue = e.target.value;
		console.log(inputName, inputValue);
		this.setState({
			[inputName]: inputValue
		});
	}
```
完整页面如下所示：
```js
import React from 'react';
import './index.scss';
class Login extends React.Component{
	constructor(props){
		super(props);
		this.state = {
			username: '',
			password: ''
		}
	}
	// 输入框改变
	onInputChange(e){
		let inputName = e.target.name, inputValue = e.target.value;
		console.log(inputName, inputValue);
		this.setState({
			[inputName]: inputValue
		});
	}
	render(){
		return (
			<div className="col-md-4 col-md-offset-4">
				<div className="panel panel-default login-panel">
				  <div className="panel-heading">欢迎登陆 - HAPPY CATHY 管理系统</div>
				  <div className="panel-body">
				   <form>
					  <div className="form-group">
					    <input type="text" 
					    name='username'
					    className="form-control" 
					    placeholder="请输入用户名"
					    onChange={e=>this.onInputChange(e)}/>
					  </div>
					  <div className="form-group">
					    <input type="password" 
					    name='password'
					    className="form-control" 
					    placeholder="请输入密码"
					    onChange={e=>this.onInputChange(e)}/>
					  </div>
					  <button type="submit" className="btn btn-primary btn-lg btn-block">登陆</button>
					</form>
				  </div>
				</div>
			</div>
		);
	}
}
export default Login;
```