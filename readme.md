# Day01_AJAX入门

## AJAX 概念和 axios 使用

### 什么是AJAX？

AJAX 是浏览器与服务器进行<mark>数据通信</mark>的技术

![13c85aa3-80f0-47b5-bdfb-a8984c5e5d8c](./Typedown/13c85aa3-80f0-47b5-bdfb-a8984c5e5d8c.png)

### 怎么用AJAX？

#### axios 使用

语法：

1. 引入 axios.js：[https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js]()

2. 使用 axios 函数
   传入配置对象
   再用 .then 回调函数接收结果，并做后续处理
   ![addc2b87-a325-46b9-af4b-39c5ede4ed6a](./Typedown/addc2b87-a325-46b9-af4b-39c5ede4ed6a.png)

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>01.AJAX概念和axios使用</title>
  </head>

  <body>
    <p class="my-p"></p>
    <!-- 
        axios库地址: https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js
        省份数据地址: http://ajax-api.itheima.net/api/province
    -->
    <script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
    <script>
      axios({
        url: "http://ajax-api.itheima.net/api/province",
      }).then((result) => {
        console.log(result.data.data);
        console.log(result.data.data.join("<br>"));
        document.querySelector(".my-p").innerHTML =
          result.data.data.join("<br>");
      });
    </script>
  </body>
</html>
```

## 认识 URL

- 为什么要认识 URL ? [mdn](https://developer.mozilla.org/zh-CN/docs/Web/Guide/AJAX/Getting_Started)
  - 虽然是后端给我的一个地址，但是哪部分标记的是服务器电脑，哪部分标记的是资源呢？所以为了和服务器有效沟通我们要认识一下

- 什么是 URL ？
  - 统一资源定位符，简称网址，用于定位网络中的资源（资源指的是：网页，图片，数据，视频，音频等等）![image20230403185206384](/E:\Javadata\2. AJAX入门到项目实战\01.AJAX\代码和笔记\代码和笔记\Day01_AJAX入门\02-笔记/images/image-20230403185206384.png)

- URL 的组成?
  - 协议，域名，资源路径（URL 组成有很多部分，我们先掌握这3个重要的部分即可）
    ![f031946a-c2a3-4419-a35e-76d0589a5f8c](./Typedown/f031946a-c2a3-4419-a35e-76d0589a5f8c.png)
    为什么要认识 URL ? [mdn](https://developer.mozilla.org/zh-CN/docs/Web/Guide/AJAX/Getting_Started)
    - 虽然是后端给我的一个地址，但是哪部分标记的是服务器电脑，哪部分标记的是资源呢？所以为了和服务器有效沟通我

http 协议：超文本传输协议，规定浏览器和服务器之间传输数据的格式

![935040c8-08b7-48c5-be55-8b520698f301](./Typedown/935040c8-08b7-48c5-be55-8b520698f301.png)

域名：标记服务器在互联网中方位

![fa6aa33b-cad9-43fb-b954-51bd31a340ad](./Typedown/fa6aa33b-cad9-43fb-b954-51bd31a340ad.png)

资源路径：标记资源在服务器下的具体位置

![bc3134ee-3651-406b-8e3c-1d52c61161e2](./Typedown/bc3134ee-3651-406b-8e3c-1d52c61161e2.png)

## URL 查询参数

定义：浏览器提供给服务器的额外信息，让服务器返回浏览器想要的数据

语法：http://xxxx.com/xxx/xxx?参数名1=值1&参数名2=值2

![9b1c3ef2-6284-4ecb-900a-12b5c7f3f8b0](./Typedown/9b1c3ef2-6284-4ecb-900a-12b5c7f3f8b0.png)

### axios－查询参数

语法：使用 axios 提供的 params 选项

注意：axios 在运行时把参数名和值，会拼接到 url?参数名=值

城市列表：http://hmajax.itheima.net/api/city?pname=河北省

![51686c32-9f2c-4a9f-a260-124f07c78a9d](./Typedown/51686c32-9f2c-4a9f-a260-124f07c78a9d.png)

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>案例_地区查询</title>
    <link
      rel="stylesheet"
      href="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/css/bootstrap.min.css"
    />
    <style>
      :root {
        font-size: 15px;
      }

      body {
        padding-top: 15px;
      }
    </style>
  </head>

  <body>
    <div class="container">
      <form id="editForm" class="row">
        <!-- 输入省份名字 -->
        <div class="mb-3 col">
          <label class="form-label">省份名字</label>
          <input
            type="text"
            value="北京"
            name="province"
            class="form-control province"
            placeholder="请输入省份名称"
          />
        </div>
        <!-- 输入城市名字 -->
        <div class="mb-3 col">
          <label class="form-label">城市名字</label>
          <input
            type="text"
            value="北京市"
            name="city"
            class="form-control city"
            placeholder="请输入城市名称"
          />
        </div>
      </form>
      <button type="button" class="btn btn-primary sel-btn">查询</button>
      <br /><br />
      <p>地区列表:</p>
      <ul class="list-group">
        <!-- 示例地区 -->
        <li class="list-group-item">东城区</li>
      </ul>
    </div>
    <script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
    <script>
      /*
      获取地区列表: http://hmajax.itheima.net/api/area
      查询参数:
        pname: 省份或直辖市名字
        cname: 城市名字
    */
      // 目标: 根据省份和城市名字, 查询地区列表
      // 1. 查询按钮-点击事件
      document.querySelector(".sel-btn").addEventListener("click", () => {
        // 2. 获取省份和城市名字
        let pname = document.querySelector(".province").value;
        let cname = document.querySelector(".city").value;

        // 3. 基于axios请求地区列表数据
        axios({
          url: "http://hmajax.itheima.net/api/area",
          params: {
            pname,
            cname,
          },
        }).then((result) => {
          // console.log(result)
          // 4. 把数据转li标签插入到页面上
          let list = result.data.list;
          console.log(list);
          let theLi = list
            .map((areaName) => `<li class="list-group-item">${areaName}</li>`)
            .join("");
          console.log(theLi);
          document.querySelector(".list-group").innerHTML = theLi;
        });
      });
    </script>
  </body>
</html>
```

## 常用请求方法和数据提交

### 常用请求方法

请求方法：对服务器资源，要执行的操作

![f498ead9-cd51-4f46-b248-91316bab6463](./Typedown/f498ead9-cd51-4f46-b248-91316bab6463.png)

### 数据提交

场景：当数据需要在服务器上保存

![c1e43fcb-31b3-4da4-b7c1-180546dcd4af](./Typedown/c1e43fcb-31b3-4da4-b7c1-180546dcd4af.png)

### axios 请求配置

url：请求的 URL 网址

<mark>method</mark>：请求的方法，<mark>GET</mark>可以省略（不区分大小写）

<mark>data</mark>：提交数据

![04950e4d-0f2b-4918-b0b3-0cc6c7a0cc6f](./Typedown/04950e4d-0f2b-4918-b0b3-0cc6c7a0cc6f.png)

### 数据提交－注册账号

需求：通过 axios 提交用户名和密码，完成注册功能

注册用户 URL 地址：http://hmajax.itheima.net/api/register

请求方法：<mark>POST</mark>

参数名：

<mark>username</mark> 用户名（中英文和数字组成，最少 8 位）

<mark>password</mark> 密码（最少 6 位）

![605fa869-4e6d-4566-a825-5a2f8560f049](./Typedown/605fa869-4e6d-4566-a825-5a2f8560f049.png)

![47322fbe-91fd-41e6-b828-96ba86c389f4](./Typedown/47322fbe-91fd-41e6-b828-96ba86c389f4.png)

### axios 错误处理

场景：再次注册相同的账号，会遇到报错信息

处理：用更直观的方式，给普通用户展示错误信息

![af0b6a3a-8914-427c-bbfd-5f6dc5652718](./Typedown/af0b6a3a-8914-427c-bbfd-5f6dc5652718.png)

语法：在 then 方法的后面，通过点语法调用 catch 方法，传入回调函数并定义形参

![5debc9f4-87b7-4d30-9733-905ebe7ea766](./Typedown/5debc9f4-87b7-4d30-9733-905ebe7ea766.png)

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>axios错误处理</title>
  </head>

  <body>
    <button class="btn">注册用户</button>
    <script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
    <script>
      /*
      注册用户: http://hmajax.itheima.net/api/register
      请求方法: POST
      参数名:
        username: 用户名 (中英文和数字组成, 最少8位)
        password: 密码 (最少6位)

      目标: 点击按钮, 通过axios提交用户和密码, 完成注册
      需求: 使用axios错误处理语法, 拿到报错信息, 弹框反馈给用户
    */
      document.querySelector(".btn").addEventListener("click", () => {
        axios({
          url: "http://hmajax.itheima.net/api/register",
          method: "post",
          data: {
            username: "itheima007",
            password: "7654321",
          },
        })
          .then((result) => {
            // 成功
            console.log(result);
          })
          .catch((error) => {
            // 失败
            // 处理错误信息
            console.log(error);
            console.log(error.response.data.message);
            alert(error.response.data.message);
          });
      });
    </script>
  </body>
</html>
```

## HTTP协议-报文

### 请求报文

请求报文的组成部分有:

1. 请求行：请求方法，`URL`，协议

2. 请求头：以键值对的格式携带的附加信息，比如：`Content-Type`

3. 空行：分隔请求头，空行之后的是发送给服务器的资源

4. 请求体：发送的资源

![d53637a7-ff55-4449-9576-63162d87574d](./Typedown/d53637a7-ff55-4449-9576-63162d87574d.png)

### 响应报文

`HTTP` 协议：规定了浏览器发送及服务器返回内容的格式

响应报文：服务器按照 `HTTP` 协议要求的格式，返回给浏览器的内容

1.响应行（状态行）：协议、`HTTP` 响应状态码、状态信息

2.响应头：以键值对的格式携带的附加信息，比如：`Content-Type`

3.空行：分隔响应头，空行之后的是服务器返回的资源

4.响应体：返回的资源

![917771f8-3ae9-4e52-b351-901a9d1e1648](./Typedown/917771f8-3ae9-4e52-b351-901a9d1e1648.png)

HTTP 响应状态码：用来表明请求<mark>是否成功</mark>完成

比如：404（服务器找不到资源）

![b50e3403-873d-4c5e-91d4-1532f72f73d0](./Typedown/b50e3403-873d-4c5e-91d4-1532f72f73d0.png)

## 接口文档

接口文档：描述接口的文章 （后端工程师）

接口：使用 AJAX 和服务器通讯时，使用的 URL，请求方法，以及参数

传送门：[获取-省份列表 - B站-AJAX和黑马头条-数据管理平台](https://apifox.com/apidoc/shared/1b0dd84f-faa8-435d-b355-5a8a329e34a8/api-87683399)

![e0552c4b-cf4f-492f-b0c5-b6b2057370bc](./Typedown/e0552c4b-cf4f-492f-b0c5-b6b2057370bc.png)

## 案例 - 用户登录

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>案例_登录_提示消息</title>
    <!-- 引入bootstrap.css -->
    <link
      rel="stylesheet"
      href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.2/dist/css/bootstrap.min.css"
    />
    <!-- 公共 -->
    <style>
      html,
      body {
        background-color: #edf0f5;
        width: 100%;
        height: 100%;
        display: flex;
        justify-content: center;
        align-items: center;
      }

      .container {
        width: 520px;
        height: 540px;
        background-color: #fff;
        padding: 60px;
        box-sizing: border-box;
      }

      .container h3 {
        font-weight: 900;
      }
    </style>
    <!-- 表单容器和内容 -->
    <style>
      .form_wrap {
        color: #8b929d !important;
      }

      .form-text {
        color: #8b929d !important;
      }
    </style>
    <!-- 提示框样式 -->
    <style>
      .alert {
        transition: 0.5s;
        opacity: 0;
      }

      .alert.show {
        opacity: 1;
      }
    </style>
  </head>

  <body>
    <div class="container">
      <h3>欢迎-登录</h3>
      <!-- 登录结果-提示框 -->
      <div class="alert alert-success" role="alert">提示消息</div>
      <!-- 表单 -->
      <div class="form_wrap">
        <form>
          <div class="mb-3">
            <label for="username" class="form-label">账号名</label>
            <input type="text" class="form-control username" />
          </div>
          <div class="mb-3">
            <label for="password" class="form-label">密码</label>
            <input type="password" class="form-control password" />
          </div>
          <button type="button" class="btn btn-primary btn-login">登 录</button>
        </form>
      </div>
    </div>
    <script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
    <script>
      // 目标1：点击登录时，用户名和密码长度判断，并提交数据和服务器通信
      // 目标2：使用提示框，反馈提示消息
      // 2.1 获取提示框
      const myAlert = document.querySelector(".alert");
      /**
       * 2.2 封装提示框函数，重复调用，满足提示需求
       * 功能：
       * 1. 显示提示框
       * 2. 不同提示文字msg，和成功绿色失败红色isSuccess（true成功，false失败）
       * 3. 过2秒后，让提示框自动消失
       */
      function alertFn(msg, isSuccess) {
        // 1> 显示提示框
        myAlert.classList.add("show");

        // 2> 实现细节
        myAlert.innerText = msg;
        const bgStyle = isSuccess ? "alert-success" : "alert-danger";
        myAlert.classList.add(bgStyle);

        // 3> 过2秒隐藏
        setTimeout(() => {
          myAlert.classList.remove("show");
          // 提示：避免类名冲突，重置背景色
          myAlert.classList.remove(bgStyle);
        }, 2000);
      }

      // 1.1 登录-点击事件
      document.querySelector(".btn-login").addEventListener("click", () => {
        // 1.2 获取用户名和密码
        const username = document.querySelector(".username").value;
        const password = document.querySelector(".password").value;
        // console.log(username, password)

        // 1.3 判断长度
        if (username.length < 8) {
          alertFn("用户名必须大于等于8位", false);
          console.log("用户名必须大于等于8位");
          return; // 阻止代码继续执行
        }
        if (password.length < 6) {
          alertFn("密码必须大于等于6位", false);
          console.log("密码必须大于等于6位");
          return; // 阻止代码继续执行
        }

        // 1.4 基于axios提交用户名和密码
        // console.log('提交数据到服务器')
        axios({
          url: "http://hmajax.itheima.net/api/login",
          method: "POST",
          data: {
            username,
            password,
          },
        })
          .then((result) => {
            alertFn(result.data.message, true);
            console.log(result);
            console.log(result.data.message);
          })
          .catch((error) => {
            alertFn(error.response.data.message, false);
            console.log(error);
            console.log(error.response.data.message);
          });
      });
    </script>
  </body>
</html>
```

## form-serialize 插件

作用：<mark>快速</mark>收集表单元素的值

![7bf03c69-6a6a-4619-a549-3cee7fd9a5e3](./Typedown/7bf03c69-6a6a-4619-a549-3cee7fd9a5e3.png)

语法：

![353c4869-c4a5-455b-a8d0-45b3222b58c6](./Typedown/353c4869-c4a5-455b-a8d0-45b3222b58c6.png)

![59bc0cfc-81bc-4ac4-bdce-f5f16f1d3f1a](./Typedown/59bc0cfc-81bc-4ac4-bdce-f5f16f1d3f1a.png)

## 参考文献

1. [客户端->百度百科](https://baike.baidu.com/item/%E5%AE%A2%E6%88%B7%E7%AB%AF/101081?fr=aladdin)
2. [浏览器解释->百度百科](https://baike.baidu.com/item/%E6%B5%8F%E8%A7%88%E5%99%A8/213911?fr=aladdin)
3. [服务器解释->百度百科](https://baike.baidu.com/item/%E6%9C%8D%E5%8A%A1%E5%99%A8/100571?fr=aladdin)
4. [url解释->百度百科](https://baike.baidu.com/item/%E7%BB%9F%E4%B8%80%E8%B5%84%E6%BA%90%E5%AE%9A%E4%BD%8D%E7%B3%BB%E7%BB%9F/5937042?fromtitle=URL&fromid=110640&fr=aladdin)
5. [http协议->百度百科](https://baike.baidu.com/item/HTTP?fromtitle=HTTP%E5%8D%8F%E8%AE%AE&fromid=1276942)
6. [主机名->百度百科](https://baike.baidu.com/item/%E4%B8%BB%E6%9C%BA%E5%90%8D)
7. [端口号->百度百科](https://baike.baidu.com/item/%E7%AB%AF%E5%8F%A3%E5%8F%B)
8. [Ajax解释->百度-懂啦](https://baike.baidu.com/tashuo/browse/content?id=11fca6ecdc2c066af4c5594f&lemmaId=8425&fromLemmaModule=pcBottom&lemmaTitle=ajax)
9. [Ajax解释->MDN解释Ajax是与服务器通信而不只是请求](https://developer.mozilla.org/zh-CN/docs/Web/Guide/AJAX/Getting_Started)
10. [axios->百度(可以点击播报听读音)](https://baike.baidu.com/item/axios)
11. [axios(github)地址](https://github.com/axios/axios)
12. [axios官方推荐官网](https://axios-http.com/)
13. [axios(npmjs)地址](https://www.npmjs.com/package/axios)
14. [GET和POST区别->百度百科](https://baike.baidu.com/item/post/2171305)
15. [报文讲解->百度百科](https://baike.baidu.com/item/%E6%8A%A5%E6%96%87/3164352)
16. [HTTP状态码->百度百科](https://baike.baidu.com/item/HTTP%E7%8A%B6%E6%80%81%E7%A0%81/5053660)
17. [接口概念->百度百科

# Day02_AJAX综合案例

## 案例 - 图书管理

### Bootstrap 弹框

功能：不离开当前页面，显示单独内容，供用户操作

步骤：

1. 引入 `bootstrap.css` 和 `bootstrap.js`

2. 准备<mark>弹框标签</mark>，确认结构

3. 通过<mark>自定义属性</mark>，控制弹框的<mark>显示</mark>和<mark>隐藏</mark>

![062c695c-cbc8-4a29-a0b6-62fd642b0a75](./Typedown/062c695c-cbc8-4a29-a0b6-62fd642b0a75.png)

通过属性控制显示和隐藏

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Bootstrap 弹框</title>
    <!-- 引入bootstrap.css -->
    <link
      href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.2/dist/css/bootstrap.min.css"
      rel="stylesheet"
    />
  </head>

  <body>
    <!-- 
    目标：使用Bootstrap弹框
    1. 引入bootstrap.css 和 bootstrap.js
    2. 准备弹框标签，确认结构
    3. 通过自定义属性，控制弹框的显示和隐藏
   -->
    <button
      type="button"
      class="btn btn-primary"
      data-bs-toggle="modal"
      data-bs-target=".my-box"
    >
      显示弹框
    </button>

    <!-- 
    弹框标签
    bootstrap的modal弹框，添加modal类名（默认隐藏）
   -->
    <div class="modal my-box" tabindex="-1">
      <div class="modal-dialog">
        <!-- 弹框-内容 -->
        <div class="modal-content">
          <!-- 弹框-头部 -->
          <div class="modal-header">
            <h5 class="modal-title">Modal title</h5>
            <button
              type="button"
              class="btn-close"
              data-bs-dismiss="modal"
              aria-label="Close"
            ></button>
          </div>
          <!-- 弹框-身体 -->
          <div class="modal-body">
            <p>Modal body text goes here.</p>
          </div>
          <!-- 弹框-底部 -->
          <div class="modal-footer">
            <button
              type="button"
              class="btn btn-secondary"
              data-bs-dismiss="modal"
            >
              Close
            </button>
            <button type="button" class="btn btn-primary">Save changes</button>
          </div>
        </div>
      </div>
    </div>

    <!-- 引入bootstrap.js -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.2/dist/js/bootstrap.min.js"></script>
  </body>
</html>
```

通过JS控制显示和隐藏

语法：

![b3ae0140-e350-4e29-8aef-e1a4651f67e3](./Typedown/b3ae0140-e350-4e29-8aef-e1a4651f67e3.png)

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Bootstrap 弹框</title>
    <!-- 引入bootstrap.css -->
    <link
      href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.2/dist/css/bootstrap.min.css"
      rel="stylesheet"
    />
  </head>

  <body>
    <!-- 
    目标：使用JS控制弹框，显示和隐藏
    1. 创建弹框对象
    2. 调用弹框对象内置方法
      .show() 显示
      .hide() 隐藏
   -->
    <button type="button" class="btn btn-primary edit-btn">编辑姓名</button>

    <div class="modal name-box" tabindex="-1">
      <div class="modal-dialog">
        <div class="modal-content">
          <div class="modal-header">
            <h5 class="modal-title">请输入姓名</h5>
            <button
              type="button"
              class="btn-close"
              data-bs-dismiss="modal"
              aria-label="Close"
            ></button>
          </div>
          <div class="modal-body">
            <form action="">
              <span>姓名：</span>
              <input type="text" class="username" />
            </form>
          </div>
          <div class="modal-footer">
            <button
              type="button"
              class="btn btn-secondary"
              data-bs-dismiss="modal"
            >
              取消
            </button>
            <button type="button" class="btn btn-primary save-btn">保存</button>
          </div>
        </div>
      </div>
    </div>

    <!-- 引入bootstrap.js -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.2/dist/js/bootstrap.min.js"></script>
    <script>
      // 1. 创建弹框对象
      const modalDom = document.querySelector(".name-box");
      const modal = new bootstrap.Modal(modalDom);

      // 编辑姓名->点击->赋予默认姓名->弹框显示
      document.querySelector(".edit-btn").addEventListener("click", () => {
        document.querySelector(".username").value = "默认姓名";

        // 2. 显示弹框
        modal.show();
      });

      // 保存->点击->->获取姓名打印->弹框隐藏
      document.querySelector(".save-btn").addEventListener("click", () => {
        const username = document.querySelector(".username").value;
        console.log("模拟把姓名保存到服务器上", username);

        // 2. 隐藏弹框
        modal.hide();
      });
    </script>
  </body>
</html>
```

### 图书管理 - 渲染列表

自己的图书数据：给自己起个外号，并告诉服务器，默认会有三本书，基于这三本书做数据的增删改查

![b05be4da-4278-461f-a74b-d710f96f2c39](./Typedown/b05be4da-4278-461f-a74b-d710f96f2c39.png)

![4d623eff-a293-44fa-b71a-8442d48e5718](./Typedown/4d623eff-a293-44fa-b71a-8442d48e5718.png)

### 图书管理 - 新增图书

![9b3b0ebb-c3e9-4f14-942d-4972c79c535d](./Typedown/9b3b0ebb-c3e9-4f14-942d-4972c79c535d.png)

![d1a41293-d506-49d9-9704-1b0008d2b8ea](./Typedown/d1a41293-d506-49d9-9704-1b0008d2b8ea.png)

### 图书管理 - 删除图书

![8c6378da-56c1-4ea5-b67f-c1316029f1d4](./Typedown/8c6378da-56c1-4ea5-b67f-c1316029f1d4.png)

![dc103d18-03de-4779-b78a-094abad00924](./Typedown/dc103d18-03de-4779-b78a-094abad00924.png)

### 图书管理 - 编辑图书

![dc9173c4-d451-4749-bb56-6461da6025b3](./Typedown/dc9173c4-d451-4749-bb56-6461da6025b3.png)

![0c709436-2aa1-4161-b2c7-071ab3c04e72](./Typedown/0c709436-2aa1-4161-b2c7-071ab3c04e72.png)

## 图片上传

1. 获取图片文件对象

2. 使用 `FormData` 携带图片文件
   ![8312dbcc-cb80-45fb-9320-cfb429bc8097](./Typedown/8312dbcc-cb80-45fb-9320-cfb429bc8097.png)

3. 提交表单数据到服务器，使用图片 `url` 网址

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>图片上传</title>
  </head>

  <body>
    <!-- 文件选择元素 -->
    <input type="file" class="upload" />
    <img src="" alt="" class="my-img" />

    <script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
    <script>
      /**
       * 目标：图片上传，显示到网页上
       *  1. 获取图片文件
       *  2. 使用 FormData 携带图片文件
       *  3. 提交到服务器，获取图片url网址使用
       */
      // 文件选择元素->change改变事件
      document.querySelector(".upload").addEventListener("change", (e) => {
        // 1. 获取图片文件
        console.log(e.target.files[0]);
        // 2. 使用 FormData 携带图片文件
        const fd = new FormData();
        fd.append("img", e.target.files[0]);
        // 3. 提交到服务器，获取图片url网址使用
        axios({
          url: "http://hmajax.itheima.net/api/uploadimg",
          method: "POST",
          data: fd,
        }).then((result) => {
          console.log(result);
          // 取出图片url网址，用img标签加载显示
          const imgUrl = result.data.data.url;
          document.querySelector(".my-img").src = imgUrl;
        });
      });
    </script>
  </body>
</html>
```

## 案例 - 网站换肤

1. 选择图片上传，设置`body`背景

2. 上传成功时，保存`url`网址

3. 网页运行后，获取`url`网址使用

![98568147-65fa-4906-84b9-d5432bdb8e7b](./Typedown/98568147-65fa-4906-84b9-d5432bdb8e7b.png)

## 案例 - 个人信息设置

步骤：

1. 信息渲染

2. 头像修改

3. 提交表单

4. 结果提示

```javascript
/**
 * 目标1：信息渲染
 *  1.1 获取用户的数据
 *  1.2 回显数据到标签上
 * */
const creator = "播仔";
// 1.1 获取用户的数据
axios({
  url: "http://hmajax.itheima.net/api/settings",
  params: {
    creator,
  },
}).then((result) => {
  const userObj = result.data.data;
  // 1.2 回显数据到标签上
  Object.keys(userObj).forEach((key) => {
    if (key === "avatar") {
      // 赋予默认头像
      document.querySelector(".prew").src = userObj[key];
    } else if (key === "gender") {
      // 赋予默认性别
      // 获取性别单选框：[男radio元素，女radio元素]
      const gRadioList = document.querySelectorAll(".gender");
      // 获取性别数字：0男，1女
      const gNum = userObj[key];
      // 通过性别数字，作为下标，找到对应性别单选框，设置选中状态
      gRadioList[gNum].checked = true;
    } else {
      // 赋予默认内容
      document.querySelector(`.${key}`).value = userObj[key];
    }
  });
});

/**
 * 目标2：修改头像
 *  2.1 获取头像文件
 *  2.2 提交服务器并更新头像
 * */
// 文件选择元素->change事件
document.querySelector(".upload").addEventListener("change", (e) => {
  // 2.1 获取头像文件
  console.log(e.target.files[0]);
  const fd = new FormData();
  fd.append("avatar", e.target.files[0]);
  fd.append("creator", creator);
  // 2.2 提交服务器并更新头像
  axios({
    url: "http://hmajax.itheima.net/api/avatar",
    method: "PUT",
    data: fd,
  }).then((result) => {
    const imgUrl = result.data.data.avatar;
    // 把新的头像回显到页面上
    document.querySelector(".prew").src = imgUrl;
  });
});

/**
 * 目标3：提交表单
 *  3.1 收集表单信息
 *  3.2 提交到服务器保存
 */
/**
 * 目标4：结果提示
 *  4.1 创建toast对象
 *  4.2 调用show方法->显示提示框
 */
// 保存修改->点击
document.querySelector(".submit").addEventListener("click", () => {
  // 3.1 收集表单信息
  const userForm = document.querySelector(".user-form");
  const userObj = serialize(userForm, { hash: true, empty: true });
  userObj.creator = creator;
  // 性别数字字符串，转成数字类型
  userObj.gender = +userObj.gender;
  console.log(userObj);
  // 3.2 提交到服务器保存
  axios({
    url: "http://hmajax.itheima.net/api/settings",
    method: "PUT",
    data: userObj,
  }).then((result) => {
    // 4.1 创建toast对象
    const toastDom = document.querySelector(".my-toast");
    const toast = new bootstrap.Toast(toastDom);

    // 4.2 调用show方法->显示提示框
    toast.show();
  });
});
```

# Day03_AJAX原理

## XMLHttpRequest

### AJAX原理 - XMLHttpRequest

定义：

![3869e729-ad84-429b-94da-7a421811d005](./Typedown/3869e729-ad84-429b-94da-7a421811d005.png)

关系：`axios` 内部采用 `XMLHttpRequest` 与服务器交互

![07bccde0-36df-4ef1-bb27-cbcc67ba9f61](./Typedown/07bccde0-36df-4ef1-bb27-cbcc67ba9f61.png)

好处：掌握使用 `XHR` 与服务器进行数据交互，了解 `axios` 内部原理

### 使用 XMLHttpRequest

步骤：

1. 创建 XMLHttpRequest 对象

2. 配置<mark>请求方法</mark>和请求 url 地址

3. 监听 loadend 事件，接收<mark>响应结果</mark>

4. 发起请求

![b2b0d6c7-15f9-4765-a859-096ebc135ebe](./Typedown/b2b0d6c7-15f9-4765-a859-096ebc135ebe.png)

![e7604ab5-ba21-4074-8283-4e4cc43c7330](./Typedown/e7604ab5-ba21-4074-8283-4e4cc43c7330.png)

### XMLHttpRequest - 查询参数

定义：浏览器提供给服务器的<mark>额外信息</mark>，让服务器返回浏览器想要的数据

语法：http://xxxx.com/xxx/xxx?参数名1=值1&参数名2=值2

![7e2854ec-9621-479c-a860-97a7b7c349a9](./Typedown/7e2854ec-9621-479c-a860-97a7b7c349a9.png)

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>XMLHttpRequest_查询参数</title>
  </head>

  <body>
    <p class="city-p"></p>
    <script>
      /**
       * 目标：使用XHR携带查询参数，展示某个省下属的城市列表
       */
      const xhr = new XMLHttpRequest();
      xhr.open("GET", "http://hmajax.itheima.net/api/city?pname=辽宁省");
      xhr.addEventListener("loadend", () => {
        console.log(xhr.response);
        const data = JSON.parse(xhr.response);
        console.log(data);
        document.querySelector(".city-p").innerHTML = data.list.join("<br>");
      });
      xhr.send();
    </script>
  </body>
</html>
```

#### 小案例：地区查询

需求：输入省份和城市名字，查询地区列表

请求地址：http://hmajax.itheima.net/api/area?<mark>参数名1=值1&参数名2=值2</mark>

![40d3df66-2118-489e-8847-4525174e0edf](./Typedown/40d3df66-2118-489e-8847-4525174e0edf.png)

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>案例_地区查询</title>
    <link
      rel="stylesheet"
      href="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/css/bootstrap.min.css"
    />
    <style>
      :root {
        font-size: 15px;
      }

      body {
        padding-top: 15px;
      }
    </style>
  </head>

  <body>
    <div class="container">
      <form id="editForm" class="row">
        <!-- 输入省份名字 -->
        <div class="mb-3 col">
          <label class="form-label">省份名字</label>
          <input
            type="text"
            value="北京"
            name="province"
            class="form-control province"
            placeholder="请输入省份名称"
          />
        </div>
        <!-- 输入城市名字 -->
        <div class="mb-3 col">
          <label class="form-label">城市名字</label>
          <input
            type="text"
            value="北京市"
            name="city"
            class="form-control city"
            placeholder="请输入城市名称"
          />
        </div>
      </form>
      <button type="button" class="btn btn-primary sel-btn">查询</button>
      <br /><br />
      <p>地区列表:</p>
      <ul class="list-group">
        <!-- 示例地区 -->
        <li class="list-group-item">东城区</li>
      </ul>
    </div>
    <script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
    <script>
      /**
       * 目标: 根据省份和城市名字, 查询对应的地区列表
       */
      // 1. 查询按钮-点击事件
      document.querySelector(".sel-btn").addEventListener("click", () => {
        // 2. 收集省份和城市名字
        const pname = document.querySelector(".province").value;
        const cname = document.querySelector(".city").value;

        // 3. 组织查询参数字符串
        const qObj = {
          pname,
          cname,
        };
        // 查询参数对象 -> 查询参数字符串
        const paramsObj = new URLSearchParams(qObj);
        const queryString = paramsObj.toString();
        console.log(queryString);

        // 4. 使用XHR对象，查询地区列表
        const xhr = new XMLHttpRequest();
        xhr.open("GET", `http://hmajax.itheima.net/api/area?${queryString}`);
        xhr.addEventListener("loadend", () => {
          console.log(xhr.response);
          const data = JSON.parse(xhr.response);
          console.log(data);
          const htmlStr = data.list
            .map((areaName) => {
              return `<li class="list-group-item">${areaName}</li>`;
            })
            .join("");
          console.log(htmlStr);
          document.querySelector(".list-group").innerHTML = htmlStr;
        });
        xhr.send();
      });
    </script>
  </body>
</html>
```

### XMLHttpRequest - 数据提交

需求：通过 XHR 提交用户名和密码，完成注册功能

核心：

- 请求头设置 `Content-Type：application/json`

- 请求体携带` JSON` 字符串

![d2adba64-886f-4347-9aca-1fd699768cab](./Typedown/d2adba64-886f-4347-9aca-1fd699768cab.png)

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>XMLHttpRequest_数据提交</title>
  </head>

  <body>
    <button class="reg-btn">注册用户</button>
    <script>
      /**
       * 目标：使用xhr进行数据提交-完成注册功能
       */
      document.querySelector(".reg-btn").addEventListener("click", () => {
        const xhr = new XMLHttpRequest();
        xhr.open("POST", "http://hmajax.itheima.net/api/register");
        xhr.addEventListener("loadend", () => {
          console.log(xhr.response);
        });

        // 设置请求头-告诉服务器内容类型（JSON字符串）
        xhr.setRequestHeader("Content-Type", "application/json");
        // 准备提交的数据
        const userObj = {
          username: "itheima007",
          password: "7654321",
        };
        const userStr = JSON.stringify(userObj);
        // 设置请求体，发起请求
        xhr.send(userStr);
      });
    </script>
  </body>
</html>
```

## Promise

定义：<mark>成功和失败</mark>状态，可以关联对应处理程序

![8864a02e-eb13-4245-b572-4bc70786fca9](./Typedown/8864a02e-eb13-4245-b572-4bc70786fca9.png)

语法：

![a62140e7-83d0-4cdf-abb5-8e434e944b86](./Typedown/a62140e7-83d0-4cdf-abb5-8e434e944b86.png)

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>认识Promise</title>
  </head>

  <body>
    <script>
      /**
       * 目标：使用Promise管理异步任务
       */
      //  1. 创建promise对象
      const p = new Promise((resolve, reject) => {
        // 2. 执行异步代码
        setTimeout(() => {
          // resolve('模拟AJAX请求-成功结果')
          reject(new Error("模拟AJAX请求-失败结果"));
        }, 2000);
      });

      // 3. 获取结果
      p.then((result) => {
        console.log(result);
      }).catch((error) => {
        console.log(error);
      });
    </script>
  </body>
</html>
```

#### Promise - 三种状态

作用：了解`Promise`对象如何关联的处理函数，以及代码执行顺序

概念：一个`Promise`对象，必然处于以下几种状态之一

1. 待定（`pending`）：初始状态，既没有被兑现，也没有被拒绝

2. 已兑现（`fulfilled`）：意味着，操作成功完成

3. 已拒绝（`rejected`）：意味着，操作失败

> 注意：Promise对象一旦被兑现/拒绝就是已敲定了，状态无法再被改变

![b2483b70-1b9a-40a9-a343-e9396cf6b964](./Typedown/b2483b70-1b9a-40a9-a343-e9396cf6b964.png)

![1c96a57f-5d89-4b01-8b3f-2f298f3a631e](./Typedown/1c96a57f-5d89-4b01-8b3f-2f298f3a631e.png)

## 封装简易版 axios

### 使用Promise和XHR获取省份列表

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>案例_使用Promise+XHR_获取省份列表</title>
  </head>

  <body>
    <p class="my-p"></p>
    <script>
      /**
       * 目标：使用Promise管理XHR请求省份列表
       *  1. 创建Promise对象
       *  2. 执行XHR异步代码，获取省份列表
       *  3. 关联成功或失败函数，做后续处理
       */
      // 1. 创建Promise对象
      const p = new Promise((resolve, reject) => {
        // 2. 执行XHR异步代码，获取省份列表
        const xhr = new XMLHttpRequest();
        xhr.open("GET", "http://hmajax.itheima.net/api/province");
        xhr.addEventListener("loadend", () => {
          // xhr如何判断响应成功还是失败的？
          // 2xx开头的都是成功响应状态码
          if (xhr.status >= 200 && xhr.status < 300) {
            resolve(JSON.parse(xhr.response));
          } else {
            reject(new Error(xhr.response));
          }
        });
        xhr.send();
      });

      // 3. 关联成功或失败函数，做后续处理
      p.then((result) => {
        console.log(result);
        document.querySelector(".my-p").innerHTML = result.list.join("<br>");
      }).catch((error) => {
        // 错误对象要用console.dir详细打印
        console.dir(error);
        // 服务器返回错误提示消息，插入到p标签显示
        document.querySelector(".my-p").innerHTML = error.message;
      });
    </script>
  </body>
</html>
```

### 封装*简易axios*获取省份列表

需求：基于 Promise + XHR 封装 myAxios 函数，获取省份列表展示

步骤：

1. 定义 myAxios 函数，接收配置对象，返回 Promise 对象

2. 发起 XHR 请求，默认请求方法为 GET

3. 调用成功/失败的处理程序

4. 使用 myAxios 函数，获取省份列表展示

![8141fb32-0aff-43be-a2a1-78b0710b0511](./Typedown/8141fb32-0aff-43be-a2a1-78b0710b0511.png)

![cf09c65e-743d-4a82-820c-7640e39f463e](./Typedown/cf09c65e-743d-4a82-820c-7640e39f463e.png)

### 封装*简易axios*获取地区列表

需求：修改 myAxios 函数支持传递查询参数，获取"辽宁省"，"大连市"对应地区列表展示

步骤：

1. myAxios 函数调用后，判断 params 选项

2. 基于 URLSearchParams 转换查询参数字符串

3. 使用自己封装的 myAxios 函数展示地区列表

![371f1854-f285-415a-bef9-ed75f39bbeb3](./Typedown/371f1854-f285-415a-bef9-ed75f39bbeb3.png)

![2774ec3a-165c-406f-9174-a6e028ae8fc6](./Typedown/2774ec3a-165c-406f-9174-a6e028ae8fc6.png)

### 封装*简易axios*注册用户

需求：修改 myAxios 函数支持传递请求体数据，完成注册用户功能

步骤：

1. myAxios 函数调用后，判断 data 选项

2. 转换数据类型，在 send 方法中发送

3. 使用自己封装的 myAxios 函数完成注册用户功能

![cb352312-9294-4017-8f97-85c9f2833b79](./Typedown/cb352312-9294-4017-8f97-85c9f2833b79.png)

![deea6122-0c90-45b7-855f-942eb94f4307](./Typedown/deea6122-0c90-45b7-855f-942eb94f4307.png)

## 案例 - 天气预报

步骤：

1. 获取北京市天气数据，展示

2. 搜索城市列表，展示

3. 点击城市，显示对应天气数据

![ae24b8bf-3ad1-4abf-93f7-7f94f0d51785](./Typedown/ae24b8bf-3ad1-4abf-93f7-7f94f0d51785.png)

```javascript
/**
 * 目标1：默认显示-北京市天气
 *  1.1 获取北京市天气数据
 *  1.2 数据展示到页面
 */
// 获取并渲染城市天气函数
function getWeather(cityCode) {
  // 1.1 获取北京市天气数据
  myAxios({
    url: "http://hmajax.itheima.net/api/weather",
    params: {
      city: cityCode,
    },
  }).then((result) => {
    console.log(result);
    const wObj = result.data;
    // 1.2 数据展示到页面
    // 阳历和农历日期
    const dateStr = `<span class="dateShort">${wObj.date}</span>
    <span class="calendar">农历 
      <span class="dateLunar">${wObj.dateLunar}</span>
    </span>`;
    document.querySelector(".title").innerHTML = dateStr;
    // 城市名字
    document.querySelector(".area").innerHTML = wObj.area;
    // 当天气温
    const nowWStr = `<div class="tem-box">
    <span class="temp">
      <span class="temperature">${wObj.temperature}</span>
      <span>°</span>
    </span>
  </div>
  <div class="climate-box">
    <div class="air">
      <span class="psPm25">${wObj.psPm25}</span>
      <span class="psPm25Level">${wObj.psPm25Level}</span>
    </div>
    <ul class="weather-list">
      <li>
        <img src="${wObj.weatherImg}" class="weatherImg" alt="">
        <span class="weather">${wObj.weather}</span>
      </li>
      <li class="windDirection">${wObj.windDirection}</li>
      <li class="windPower">${wObj.windPower}</li>
    </ul>
  </div>`;
    document.querySelector(".weather-box").innerHTML = nowWStr;
    // 当天天气
    const twObj = wObj.todayWeather;
    const todayWStr = `<div class="range-box">
    <span>今天：</span>
    <span class="range">
      <span class="weather">${twObj.weather}</span>
      <span class="temNight">${twObj.temNight}</span>
      <span>-</span>
      <span class="temDay">${twObj.temDay}</span>
      <span>℃</span>
    </span>
  </div>
  <ul class="sun-list">
    <li>
      <span>紫外线</span>
      <span class="ultraviolet">${twObj.ultraviolet}</span>
    </li>
    <li>
      <span>湿度</span>
      <span class="humidity">${twObj.humidity}</span>%
    </li>
    <li>
      <span>日出</span>
      <span class="sunriseTime">${twObj.sunriseTime}</span>
    </li>
    <li>
      <span>日落</span>
      <span class="sunsetTime">${twObj.sunsetTime}</span>
    </li>
  </ul>`;
    document.querySelector(".today-weather").innerHTML = todayWStr;

    // 7日天气预报数据展示
    const dayForecast = wObj.dayForecast;
    const dayForecastStr = dayForecast
      .map((item) => {
        return `<li class="item">
      <div class="date-box">
        <span class="dateFormat">${item.dateFormat}</span>
        <span class="date">${item.date}</span>
      </div>
      <img src="${item.weatherImg}" alt="" class="weatherImg">
      <span class="weather">${item.weather}</span>
      <div class="temp">
        <span class="temNight">${item.temNight}</span>-
        <span class="temDay">${item.temDay}</span>
        <span>℃</span>
      </div>
      <div class="wind">
        <span class="windDirection">${item.windDirection}</span>
        <span class="windPower">${item.windPower}</span>
      </div>
    </li>`;
      })
      .join("");
    // console.log(dayForecastStr)
    document.querySelector(".week-wrap").innerHTML = dayForecastStr;
  });
}

// 默认进入网页-就要获取天气数据（北京市城市编码：'110100'）
getWeather("110100");

/**
 * 目标2：搜索城市列表
 *  2.1 绑定input事件，获取关键字
 *  2.2 获取展示城市列表数据
 */
// 2.1 绑定input事件，获取关键字
document.querySelector(".search-city").addEventListener("input", (e) => {
  console.log(e.target.value);
  // 2.2 获取展示城市列表数据
  myAxios({
    url: "http://hmajax.itheima.net/api/weather/city",
    params: {
      city: e.target.value,
    },
  }).then((result) => {
    console.log(result);
    const liStr = result.data
      .map((item) => {
        return `<li class="city-item" data-code="${item.code}">${item.name}</li>`;
      })
      .join("");
    console.log(liStr);
    document.querySelector(".search-list").innerHTML = liStr;
  });
});

/**
 * 目标3：切换城市天气
 *  3.1 绑定城市点击事件，获取城市code值
 *  3.2 调用获取并展示天气的函数
 */
// 3.1 绑定城市点击事件，获取城市code值
document.querySelector(".search-list").addEventListener("click", (e) => {
  if (e.target.classList.contains("city-item")) {
    // 只有点击城市li才会走这里
    const cityCode = e.target.dataset.code;
    console.log(cityCode);
    // 3.2 调用获取并展示天气的函数
    getWeather(cityCode);
  }
});
```

# Day04_AJAX进阶

## 同步代码和异步代码

[同步代码](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Extensions/Async_JS/Introducing#%E5%90%8C%E6%AD%A5%E7%BC%96%E7%A8%8B)：

![961f477e-c613-41c1-9abc-447ab92ff36e](./Typedown/961f477e-c613-41c1-9abc-447ab92ff36e.png)

[异步代码](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Extensions/Async_JS/Introducing)：

![f9e01f8c-5e7f-4cd0-9601-b577f91dcafd](./Typedown/f9e01f8c-5e7f-4cd0-9601-b577f91dcafd.png)

同步代码：逐行执行，需<mark>原地等待结果</mark>后，才继续向下执行

异步代码：调用后<mark>耗时</mark>，不阻塞代码继续执行（不必原地等待），在将来完成后触发一个<mark>回调函数</mark>

## 回调函数地狱和 Promise 链式调用

### 回调函数地狱

需求：展示默认第一个省，第一个城市，第一个地区在下拉菜单中

概念：在回调函数中<mark>嵌套</mark>回调函数，一直嵌套下去就形成了<mark>回调函数地狱</mark>

缺点：可读性差，异常无法捕获，耦合性严重，牵一发动全身

![b6c0e1ba-0a7a-474e-8776-e988e3030fd9](./Typedown/b6c0e1ba-0a7a-474e-8776-e988e3030fd9.png)

![e36d88a9-fa48-405f-9e69-e2701cfa29b0](./Typedown/e36d88a9-fa48-405f-9e69-e2701cfa29b0.png)

### Promise - 链式调用

概念：依靠 `then()` 方法会返回一个新生成的 `Promise` 对象特性，继续串联下一环任务，直到结束

细节：`then()` 回调函数中的返回值，会影响新生成的 `Promise` 对象最终状态和结果

好处：通过链式调用，<mark>解决回调函数嵌套问题</mark>

![ecea0f4f-c1d0-430b-970a-5c4b6141b6ec](./Typedown/ecea0f4f-c1d0-430b-970a-5c4b6141b6ec.png)

![7f18f29d-ecf1-49a2-a65e-15966d88ed19](./Typedown/7f18f29d-ecf1-49a2-a65e-15966d88ed19.png)

### Promise 链式应用

目标：使用 Promise 链式调用，解决回调函数地狱问题

做法：每个 Promise 对象中管理一个异步任务，用 then 返回 Promise 对象，串联起来

![d7c452f7-ba6b-45c7-9497-d541e8bf13df](./Typedown/d7c452f7-ba6b-45c7-9497-d541e8bf13df.png)

![3c35af79-307c-4e5e-bc05-cd27d3364c0c](./Typedown/3c35af79-307c-4e5e-bc05-cd27d3364c0c.png)

## async 和 await 使用

[定义](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Statements/async_function)：

![42787502-0938-48e2-b153-6d423ad1de76](./Typedown/42787502-0938-48e2-b153-6d423ad1de76.png)

概念： 在 async 函数内，使用 await 关键字取代 then 函数，<mark>等待</mark>获取 Promise 对象<mark>成功状态的结果值</mark>

实例：

![64a0e1f5-2117-4ccc-afa3-435f8822f3de](./Typedown/64a0e1f5-2117-4ccc-afa3-435f8822f3de.png)

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>async函数和await_解决回调函数地狱</title>
  </head>

  <body>
    <form>
      <span>省份：</span>
      <select>
        <option class="province"></option>
      </select>
      <span>城市：</span>
      <select>
        <option class="city"></option>
      </select>
      <span>地区：</span>
      <select>
        <option class="area"></option>
      </select>
    </form>
    <script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
    <script>
      /**
       * 目标：掌握async和await语法，解决回调函数地狱
       * 概念：在async函数内，使用await关键字，获取Promise对象"成功状态"结果值
       * 注意：await必须用在async修饰的函数内（await会阻止"异步函数内"代码继续执行，原地等待结果）
       */
      // 1. 定义async修饰函数
      async function getData() {
        // 2. await等待Promise对象成功的结果
        const pObj = await axios({
          url: "http://hmajax.itheima.net/api/province",
        });
        const pname = pObj.data.list[0];
        const cObj = await axios({
          url: "http://hmajax.itheima.net/api/city",
          params: { pname },
        });
        const cname = cObj.data.list[0];
        const aObj = await axios({
          url: "http://hmajax.itheima.net/api/area",
          params: { pname, cname },
        });
        const areaName = aObj.data.list[0];

        document.querySelector(".province").innerHTML = pname;
        document.querySelector(".city").innerHTML = cname;
        document.querySelector(".area").innerHTML = areaName;
      }

      getData();
    </script>
  </body>
</html>
```

#### async函数和await\_捕获错误

使用：

![6472826e-b987-4bcb-a2de-45bbae37cac6](./Typedown/6472826e-b987-4bcb-a2de-45bbae37cac6.png)

语法：

![e65a8631-4256-4fe7-8e96-a6a9a6ff9f6e](./Typedown/e65a8631-4256-4fe7-8e96-a6a9a6ff9f6e.png)

![7ce5bb3e-a337-4a9b-8a7b-df4a14ed11b2](./Typedown/7ce5bb3e-a337-4a9b-8a7b-df4a14ed11b2.png)

## 事件循环-EventLoop

> 好处：掌握 JavaScript 是如何安排和运行代码的

![6435e7da-638e-41d4-bbde-268ffaa660fd](./Typedown/6435e7da-638e-41d4-bbde-268ffaa660fd.png)

概念：

![196579ad-1d75-4592-9ae0-9df90eb85c53](./Typedown/196579ad-1d75-4592-9ae0-9df90eb85c53.png)

原因：JavaScript 单线程（某一刻只能执行一行代码），为了让耗时代码不阻塞其他代码运行，设计了事件循环模型

#### 事件循环 - 执行过程

定义：执行代码和收集异步任务的模型，在调用栈空闲，反复调用任务队列里回调函数的执行机制，就叫事件循环

![73b980cf-9d95-4581-8df2-b195d6c0b4f8](./Typedown/73b980cf-9d95-4581-8df2-b195d6c0b4f8.png)

#### 宏任务与微任务

`ES6` 之后引入了 `Promise` 对象， 让 `JS` 引擎也可以发起异步任务

异步任务分为：

- 宏任务：由浏览器环境执行的异步代码

- 微任务：由 `JS` 引擎环境执行的异步代码

![f8a41982-9702-4169-9fe8-97e946a3b36e](./Typedown/f8a41982-9702-4169-9fe8-97e946a3b36e.png)

![d9760c28-feeb-4489-b16f-b811de10a746](./Typedown/d9760c28-feeb-4489-b16f-b811de10a746.png)

![da858ed9-1b14-4b28-a003-9385a4576f74](./Typedown/da858ed9-1b14-4b28-a003-9385a4576f74.png)

1. 执行第一个 script 脚本事件宏任务，里面同步代码

2. 遇到 宏任务/微任务 交给宿主环境，有结果回调函数进入对应队

3. 当执行栈空闲时，清空微任务队列，再执行下一个宏任务，从1再来

## Promise.all 静态方法

概念：合并多个 `Promise` 对象，等待所有<mark>同时成功</mark>完成（或某一个失败），做后续逻辑

![b3d2ccfe-4084-4421-9a3a-64c9264f7be0](./Typedown/b3d2ccfe-4084-4421-9a3a-64c9264f7be0.png)

语法：

![84d701fc-a177-41ed-a63d-9656aff40742](./Typedown/84d701fc-a177-41ed-a63d-9656aff40742.png)

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Promise的all方法</title>
  </head>

  <body>
    <ul class="my-ul"></ul>
    <script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
    <script>
      /**
       * 目标：掌握Promise的all方法作用，和使用场景
       * 业务：当我需要同一时间显示多个请求的结果时，就要把多请求合并
       * 例如：默认显示"北京", "上海", "广州", "深圳"的天气在首页查看
       * code：
       * 北京-110100
       * 上海-310100
       * 广州-440100
       * 深圳-440300
       */
      // 1. 请求城市天气，得到Promise对象
      const bjPromise = axios({
        url: "http://hmajax.itheima.net/api/weather",
        params: { city: "110100" },
      });
      const shPromise = axios({
        url: "http://hmajax.itheima.net/api/weather",
        params: { city: "310100" },
      });
      const gzPromise = axios({
        url: "http://hmajax.itheima.net/api/weather",
        params: { city: "440100" },
      });
      const szPromise = axios({
        url: "http://hmajax.itheima.net/api/weather",
        params: { city: "440300" },
      });

      // 2. 使用Promise.all，合并多个Promise对象
      const p = Promise.all([bjPromise, shPromise, gzPromise, szPromise]);
      p.then((result) => {
        // 注意：结果数组顺序和合并时顺序是一致
        console.log(result);
        const htmlStr = result
          .map((item) => {
            return `<li>${item.data.data.area} --- ${item.data.data.weather}</li>`;
          })
          .join("");
        document.querySelector(".my-ul").innerHTML = htmlStr;
      }).catch((error) => {
        console.dir(error);
      });
    </script>
  </body>
</html>
```

## 案例 - 商品分类

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>案例_分类导航</title>
    <link rel="stylesheet" href="./css/index.css" />
  </head>

  <body>
    <!-- 大容器 -->
    <div class="container">
      <div class="sub-list">
        <div class="item">
          <h3>分类名字</h3>
          <ul>
            <li>
              <a href="javascript:;">
                <img
                  src="http://zhoushugang.gitee.io/erabbit-client-pc-static/uploads/img/category%20(9).png"
                />
                <p>巧克力</p>
              </a>
            </li>
            <li>
              <a href="javascript:;">
                <img
                  src="http://zhoushugang.gitee.io/erabbit-client-pc-static/uploads/img/category%20(9).png"
                />
                <p>巧克力</p>
              </a>
            </li>
            <li>
              <a href="javascript:;">
                <img
                  src="http://zhoushugang.gitee.io/erabbit-client-pc-static/uploads/img/category%20(9).png"
                />
                <p>巧克力</p>
              </a>
            </li>
          </ul>
        </div>
      </div>
    </div>
    <script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
    <script>
      /**
       * 目标：把所有商品分类“同时”渲染到页面上
       *  1. 获取所有一级分类数据
       *  2. 遍历id，创建获取二级分类请求
       *  3. 合并所有二级分类Promise对象
       *  4. 等待同时成功后，渲染页面
       */
      // 1. 获取所有一级分类数据
      axios({
        url: "http://hmajax.itheima.net/api/category/top",
      }).then((result) => {
        console.log(result);
        // 2. 遍历id，创建获取二级分类请求
        const secPromiseList = result.data.data.map((item) => {
          return axios({
            url: "http://hmajax.itheima.net/api/category/sub",
            params: {
              id: item.id, // 一级分类id
            },
          });
        });
        console.log(secPromiseList); // [二级分类请求Promise对象，二级分类请求Promise对象，...]
        // 3. 合并所有二级分类Promise对象
        const p = Promise.all(secPromiseList);
        p.then((result) => {
          console.log(result);
          // 4. 等待同时成功后，渲染页面
          const htmlStr = result
            .map((item) => {
              const dataObj = item.data.data; // 取出关键数据对象
              return `<div class="item">
        <h3>${dataObj.name}</h3>
        <ul>
          ${dataObj.children
            .map((item) => {
              return `<li>
            <a href="javascript:;">
              <img src="${item.picture}">
              <p>${item.name}</p>
            </a>
          </li>`;
            })
            .join("")}
        </ul>
      </div>`;
            })
            .join("");
          console.log(htmlStr);
          document.querySelector(".sub-list").innerHTML = htmlStr;
        });
      });
    </script>
  </body>
</html>
```

## 案例 - 学习反馈

### 学习反馈 - 省市区切换

需求：完成省市区切换效果

步骤：

1. 设置省份数据到下拉菜单

2. 切换省份，设置城市数据到下拉菜单，并清空地区下拉菜单

3. 切换城市，设置地区数据到下拉菜单

![d1233fe3-a330-493e-9d94-5c3acc0b89a1](./Typedown/d1233fe3-a330-493e-9d94-5c3acc0b89a1.png)

### 学习反馈 - 数据提交

需求：收集学习反馈数据，提交保存

步骤：

1. 监听提交按钮的点击事件

2. 依靠插件收集表单数据

3. 基于 `axios` 提交保存，显示结果

![b6ef39b0-f5ab-4366-8712-869f97532111](./Typedown/b6ef39b0-f5ab-4366-8712-869f97532111.png)

# 黑马头条-数据管理平台

## 项目介绍

黑马头条-数据管理平台：对IT资讯移动网站的数据，进行<mark>数据管理</mark>

数据管理平台-演示：配套代码在本地运行

[移动网站-演示](http://geek.itheima.net/)

![69962e00-15ec-4c16-9d3e-cf78794eb8be](./Typedown/69962e00-15ec-4c16-9d3e-cf78794eb8be.png)

功能：

1. 登录和权限判断

2. 查看文章内容列表（筛选，分页）

3. 编辑文章（数据回显）

4. 删除文章

5. 发布文章（图片上传，富文本编辑器）

## 项目准备

技术：

- 基于 `Bootstrap` 搭建网站标签和样式

- 集成 `wangEditor` 插件实现富文本编辑器

- 使用原生 `JS` 完成增删改查等业务

- 基于 `axios` 与黑马头条线上接口交互

- 使用 `axios` 拦截器进行权限判断

项目准备：准备配套的素材代码

包含：`html`，`css`，`js`，静态图片，第三方插件等等

目录管理：建议这样管理，方便查找

- `assets`：资源文件夹（图片，字体等）

- `lib`：资料文件夹（第三方插件，例如：`form-serialize`）

- `page`：页面文件夹

- `utils`：实用程序文件夹（工具插件）

![05f88397-ac3e-4210-b770-47601cc9e622](./Typedown/05f88397-ac3e-4210-b770-47601cc9e622.png)

## 验证码登录

目标：完成验证码登录，后端设置验证码默认为 246810

原因：因为短信接口不是免费的，防止攻击者恶意盗刷

步骤：

1. 在 utils/request.js 配置 axios <mark>请求基地址</mark>

作用：提取公共前缀地址，配置后 axios 请求时都会 baseURL + url

2. 收集手机号和验证码数据

3. 基于 axios 调用验证码登录接口

4. 使用 Bootstrap 的 Alert 警告框反馈结果给用户

配置url基地址

```javascript
// axios 公共配置
// 基地址
axios.defaults.baseURL = "http://geek.itheima.net";
```

收集手机号和验证码数据并进行判断

```javascript
/**
 * 目标1：验证码登录
 * 1.1 在 utils/request.js 配置 axios 请求基地址
 * 1.2 收集手机号和验证码数据
 * 1.3 基于 axios 调用验证码登录接口
 * 1.4 使用 Bootstrap 的 Alert 警告框反馈结果给用户
 */

// 1.2 收集手机号和验证码数据
const form = document.querySelector(".login-form");

document.querySelector(".btn-primary").addEventListener("click", async () => {
  const formData = serialize(form, { hash: true, empty: true });
  const { mobile, code } = formData;
  try {
    const result = await axios({
      url: "/v1_0/authorizations",
      method: "POST",
      data: {
        mobile,
        code,
      },
    });
    console.log(result);
    myAlert(true, "登录成功");
  } catch (error) {
    console.dir(error.response.data.message);
    myAlert(false, error.response.data.message);
  }
});
```

![8655e0e2-bff2-43a8-9707-3d3006437bcb](./Typedown/8655e0e2-bff2-43a8-9707-3d3006437bcb.png)

## token 的介绍与使用

概念：访问权限的<mark>令牌</mark>，本质上是一串<mark>字符串</mark>

创建：正确登录后，由后端签发并返回

作用：判断是否有<mark>登录状态</mark>等，控制访问权限

![0bbc8334-8ae1-413d-ae0e-766968c0580f](./Typedown/0bbc8334-8ae1-413d-ae0e-766968c0580f.png)

注意：<mark>前端</mark>只能判断 token <mark>有无</mark>，而后端才能判断 token 的有效性

目标：只有登录状态，才可以访问内容页面

步骤：

1. 在 utils/auth.js 中判断无 token 令牌字符串，则强制跳转到登录页（手动修改地址栏测试）

2. 在登录成功后，保存 token 令牌字符串到本地，再跳转到首页（手动修改地址栏测试）

![905c7c7e-4f8c-4ee5-8941-1f94327d4294](./Typedown/905c7c7e-4f8c-4ee5-8941-1f94327d4294.png)

![b2cd4d2f-3f21-47af-9557-d2a40a9eaa0c](./Typedown/b2cd4d2f-3f21-47af-9557-d2a40a9eaa0c.png)

## 个人信息设置和 axios 请求拦截器

需求：设置用户昵称

语法：`axios` 可以在 `headers` 选项传递请求头参数

![fff18759-372c-4be3-bfb8-99eae4ad4932](./Typedown/fff18759-372c-4be3-bfb8-99eae4ad4932.png)

![57a4e29e-ce8f-402e-ac92-49ab9f539c8e](./Typedown/57a4e29e-ce8f-402e-ac92-49ab9f539c8e.png)

问题：很多接口，都需要携带 token 令牌字符串

解决：在[请求拦截器](https://www.axios-http.cn/docs/interceptors)<mark>统一</mark>设置公共 headers 选项

axios 请求拦截器：发起请求<mark>之前</mark>，触发的配置函数，对请求参数进行<mark>额外配置</mark>

![0ddfd90a-661f-401c-97bd-d03313e26595](./Typedown/0ddfd90a-661f-401c-97bd-d03313e26595.png)

## axios 响应拦截器和身份验证失败

axios 响应拦截器：响应回到 `then/catch` 之前，触发的<mark>拦截函数</mark>，对<mark>响应结果统一处理</mark>

例如：身份验证失败，统一判断并做处理

![62ff53d3-7d07-4023-817b-c0380a09303f](./Typedown/62ff53d3-7d07-4023-817b-c0380a09303f.png)

## 优化-axios 响应结果

目标：`axios` 直接接收服务器返回的响应结果

![25c85422-5343-498d-b8fe-07f5825516df](./Typedown/25c85422-5343-498d-b8fe-07f5825516df.png)

## 发布文章-富文本编辑器

富文本：带样式，多格式的文本，在前端一般使用标签配合内联样式实现

富文本编辑器：用于编写富文本内容的容器

![01dbe416-e635-47bc-b4b1-610b690fc452](./Typedown/01dbe416-e635-47bc-b4b1-610b690fc452.png)

![78039659-d870-4197-967a-08c88b78be4f](./Typedown/78039659-d870-4197-967a-08c88b78be4f.png)

目标：发布文章页，富文本编辑器的集成

使用：`wangEditor` 插件

[步骤](https://www.wangeditor.com/v5/getting-started.html)：参考文档

1. 引入 `CSS` 定义样式

2. 定义 `HTML` 结构

3. 引入 `JS` 创建编辑器

4. 监听内容改变，保存在隐藏文本域（便于后期收集）

第一步：引入富文本编辑器及对应的js

![4b6a8679-4937-4419-a89a-9f018585a039](./Typedown/4b6a8679-4937-4419-a89a-9f018585a039.png)

![86675482-98d1-4e88-9762-2c79aa037044](./Typedown/86675482-98d1-4e88-9762-2c79aa037044.png)

第二步：设置css属性

![3058e244-fbad-43f9-a41a-7265807b3f40](./Typedown/3058e244-fbad-43f9-a41a-7265807b3f40.png)

第三步：设置js

![4e200fc0-8a58-4e5c-a06a-dfccea5abb16](./Typedown/4e200fc0-8a58-4e5c-a06a-dfccea5abb16.png)

## 发布文章-频道列表

目标：展示频道列表，供用户选择

步骤：

1. 获取频道列表数据

2. 展示到下拉菜单中

![b96e6d1c-49b2-4e83-a705-341211a3e63f](./Typedown/b96e6d1c-49b2-4e83-a705-341211a3e63f.png)![b8cc6681-5563-4c31-a2d8-3e7bcbd03602](./Typedown/b8cc6681-5563-4c31-a2d8-3e7bcbd03602.png)

## 发布文章-封面设置

目标：文章封面的设置

步骤：

1. 准备标签结构和样式

2. 选择文件并保存在 `FormData`

3. 单独上传图片并得到图片 `URL` 地址

4. 回显并切换 `img` 标签展示（隐藏 + 号上传标签）

注意：图片地址临时存储在 `img` 标签上，并未和文章关联保存

![1e108bdc-bc18-4bda-8e78-2a8b020316f1](./Typedown/1e108bdc-bc18-4bda-8e78-2a8b020316f1.png)![3fa72ee6-4e73-4b21-9679-f7b854cce0e0](./Typedown/3fa72ee6-4e73-4b21-9679-f7b854cce0e0.png)

## 发布文章-收集并保存

目标：收集文章内容，并提交保存

步骤：

1. 基于 `form-serialize` 插件收集表单数据对象

2. 基于 `axios` 提交到服务器保存

3. 调用 `Alert` 警告框反馈结果给用户

4. 重置表单并跳转到列表页

![04f4094a-f753-4dd4-a50b-b28c89e2b0ca](./Typedown/04f4094a-f753-4dd4-a50b-b28c89e2b0ca.png)

## 内容管理-文章列表展示

目标：获取文章列表并展示

步骤：

1. 准备查询参数对象

2. 获取文章列表数据

3. 展示到指定的标签结构中

![b72cd64e-ab2f-4c5a-859d-79fe0753fc2d](./Typedown/b72cd64e-ab2f-4c5a-859d-79fe0753fc2d.png)

## 内容管理-筛选功能

目标：根据筛选条件，获取匹配数据展示

步骤：

1. 设置频道列表数据

2. 监听筛选条件改变，保存查询信息到查询参数对象

3. 点击筛选时，传递查询参数对象到服务器

4. 获取匹配数据，覆盖到页面展示

![5261f851-ee5a-4d18-8de7-13c753475014](./Typedown/5261f851-ee5a-4d18-8de7-13c753475014.png)

内容管理-分页功能

目标：完成文章列表，分页管理功能

步骤：

1. 保存并设置文章<mark>总条数</mark>

2. 点击下一页，做<mark>临界值判断</mark>，并<mark>切换页码参数</mark>请求最新数据

3. 点击上一页，做临界值判断，并切换页码参数<mark>请求最新数据</mark>

![99006115-fa6f-4130-bd1f-61eb795bb510](./Typedown/99006115-fa6f-4130-bd1f-61eb795bb510.png)

## 内容管理-删除功能

目标：完成删除文章功能

步骤：

1. 关联<mark>文章 id</mark> 到删除图标

2. 点击删除时，获取文章 id

3. 调用<mark>删除接口</mark>，传递文章 id 到服务器

4. <mark>重新获取</mark>文章列表，并覆盖展示

![342c6fb2-fa3b-48c6-8b4f-1993ef9af2ee](./Typedown/342c6fb2-fa3b-48c6-8b4f-1993ef9af2ee.png)

## 内容管理-删除最后一条

目标：在删除<mark>最后一页，最后一条</mark>时有 Bug

解决：

1. 删除成功时，判断 <mark>DOM 元素只剩一条</mark>，让当前页码 <mark>page--</mark>

2. 注意，当前页码为 1 时不能继续向前翻页

3. 重新设置页码数，获取最新列表展示

![8bc1f123-31a1-4bbd-90ce-385b37ab6ac4](./Typedown/8bc1f123-31a1-4bbd-90ce-385b37ab6ac4.png)
