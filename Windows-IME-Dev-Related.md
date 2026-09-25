## 关于窗口置顶的一些问题

有两种思路可以将输入法的候选框口全局置顶。

- 在 dll 中窗口一个宿主的子窗口。然后在进程内调整一下 z 序。
- 在单独的进程绘制候选窗口，可以利用 uiaccess 机制，关于这一点，可以参考以下文档链接：

- <https://blog.walterlv.com/post/run-desktop-application-above-windows-application.html>
- <https://github.com/killtimer0/uiaccess>
- <https://blog.adeltax.com/window-z-order-in-windows-10/>