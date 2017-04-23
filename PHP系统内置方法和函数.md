1. 防止浏览器注入，可以使用系统内置方法 `Common::sfilter（）` 进行过滤。例如
`Common::sfilter($_REQUEST['act']);`


2. 系统内置Header，可以进行跳转 `Common::base_header（）` 例如`Common::base_header("Location:".$_lang['host']."member/bind\n");`

3. 页面标题显示内容 `$tp->assign('title','搜索');`

4. 数据库操作使用`$DB`类 `$Db->query(）`   `$Db->insert(）`  ` $Db->update(）`  `$Db->delete(）`

5. 操作数据库首先要使用 `$Base->table('tablename')` 获取表前缀



