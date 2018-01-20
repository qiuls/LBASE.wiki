# LBASE 框架
* 目录
* app    主目录
 * - front 分项目目录
 * - controller 控制器
 * - model   数据模型层
* config 配置
* route 路由文件夹
 * - Route.php 路由文件
* public  公共文件
 * - index.php 服务器指向地址
* vardor  插件和系统文件
* base   系统类
 *  - autoload 自动加载
 *  - config   系统配置文件
 * * src     访问配置文件类
 * * database.php 系统数据库配置文件
 * - controller 基类控制器
 * - model     系统数据模型
 * - traits   代码复用
 * app.php  系统启动文件

***


### 数据模型使用
* 更新 $model = new User();
* $model->url = 'qls11';
* $model->save(1)
* 更新主键为1的数据;
* ||
* $model = User::where('id',1)->findOne();
* $model->url = 'qls11';$model->save()
* 更新主键为1的数据;

* 添加
* $model = new User();
* $model->url = 'qls11';
* $model->save();
* 查询
* select User::where('id',1)->findOne()
* ||
* 复杂where查询
* User::where([['id','=',1],['id','=',2]],'or')->findAll() and链接查询
* User::orWhere([['id','=',1],['id','=',2]],'or')->findAll()  or查询
* 删除
* User::delete('主键')  || User::where(条件)->delete()

***

### 日志使用

use Base\Facade\Log; 导入日志类
Log::message('我是lbase'); 就可以了 非常简单

***

### 门面使用

* 门面有诸多优点，其提供了简单、易记的语法，让我们无需记住长长的类名即可使用Laravel提供的功能特性，此外，由于他们对PHP动态方法的独特用法，使得它们很容易测试。
* 在 LBASE应用中，门面就是一个为容器中对象提供访问方式的类。该机制原理由 Facade 类实现。 LBASE 自带的门面，以及我们创建的自定义门面，都会继承自  Base\Facade 基类。

* 门面类只需要实现一个方法：getFacadeClassName。正是 getFacadeClassName 方法定义了从容器中解析什么，然后Facade 基类使用魔术方法 __callStatic() 从你的门面中调用解析对象。
*
* namespace Base\Facade;
* use Base\Tool\Log as LogMessage; //此类名为日志逻辑类 
* class Log extends Facade 
* {
*  public static function getFacadeClassName()
*  {
*      return LogMessage::class;
*  }
* }
* 然后
* use Base\Facade\Log; 导入日志类
* Log::message('我是lbase'); 就可以了 非常简单


### 路由 类似laravel的写法 

* 
*  路由分组 支持命名空间 和 prefix 前缀
*  
* use Base\Route\Route; 导入路由类

1.  Route::group(['prefix' => 'index'],function()
1.  {
1.      Route::get('route','IndexController@route'); 对应路由 /index/route 
1.      Route::get('rely','IndexController@rely');
1.  });


1.  Route::group(['namespace' => 'V1'],function()
1.  {
1.      Route::group(['namespace' => 'Test'],function()
1.      {
1.        Route::get('route','IndexController@route');对应路由 /route  对应命名空间 V1/Test/IndexController
1.         Route::get('rely','IndexController@rely');
1.     });

1. });


***

### 有问题反馈
在使用中有任何问题，欢迎反馈给我，可以用以下联系方式跟我交流

* 邮件(qlsindex@139.com)
* QQ: 1805668790

### 捐助开发者
*  在兴趣的驱动下,写一个`免费`的东西，有欣喜，也还有汗水，希望你喜欢我的作品，同时也能支持一下。
*  当然，有钱捧个钱场（下角的爱心标志，支持支付宝和PayPal捐助），没钱捧个人场，谢谢各位。
*  [支付宝收款](https://github.com/qiuls/lin/blob/master/storage/image/20180109175947.jpg "支付宝收款")

### 关于作者  form  qls