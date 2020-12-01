## [#qq邮箱# #自动化脚本# 删除收信规则](https://shenzilong.cn/record/%E6%AF%8F%E6%97%A5%E6%80%BB%E7%BB%93/2020/12%E6%9C%88.html#qq%E9%82%AE%E7%AE%B1---%E8%87%AA%E5%8A%A8%E5%8C%96%E8%84%9A%E6%9C%AC--%E5%88%A0%E9%99%A4%E6%94%B6%E4%BF%A1%E8%A7%84%E5%88%99)

之前因为一些原因在qq邮箱中添加了很多的收信规则，现在想删除。但一个一个点实在太麻烦了，故写了如下脚本

```javascript
const qAll = (s) => top[1].document.querySelectorAll(s);

setInterval(() => {
  [...qAll(`[id*="ruleRc_"]`)]
    .filter((el) => el.textContent.includes("移动到 邮件归档"))[0]
    .querySelector(" div.col3 > a:nth-child(2)")
    .click();
  setTimeout(() => {
    document.querySelector("#QMconfirm_QMDialog_confirm").click();
  }, 100);
}, 1000);
```

这个脚本很容易懂，也可以很容易的修改其中自定义的过滤规则来决定要删除什么样的收信规则

