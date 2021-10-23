经过半年仔细调查和查阅相关记录信息，我这里列出一些关键性证据，证明杨晓东（网名savorboard）在dotnetcore/npoi项目中更像是一个项目经理或者市场推广人员，而不是主要开发人员。话说国内现在技术社区风气都是这样的吗？各种白嫖+项目管理，然后拿过来就是独立项目？你敢拍胸脯说dotnetcore/npoi是你的项目吗？你实际花了多少人天项目上你心里不清楚？借着NPOI的流量推你自己的CAP，你还好意思来黑你的恩人，我印象中的成都人可不是这样的。

注：以下将称呼Dotnetcore/NPOI事件的主角杨晓东为YXD。

A. DotNetCore.NPOI的原始代码来源Joshcomley的NPOI.Core项目

DotNetCore.NPOI最初fork的不是tonyqus/npoi而是https://github.com/joshcomley/Npoi.Core ，所以可能我之前错怪他了，他确实没有故意删git history，但是他占有了joshcomley老兄的成果，还吹是自己做的.net core迁移。不信你们可以看看commits里yang-xiaodong实际的代码贡献量。

不要问为什么我会知道这些，我都说了git history是要看的，自己好好再去看看dotnetcore.npoi的commits，不要整天乱喷，特别是其他go，javaer的网红们，吃瓜还是要讲武德的，技术圈不是娱乐圈，不能只看脸，还是要看代码的！还是要看代码的！还是要看代码的！

B. github协助断开的是dotnetcore/npoi与NPOI.Core的fork关系，而不是与tonyqus/npoi的关系
其实清git history是有点难度的，其实我之前也研究了一下怎么在github里清除git history。因为这种技能别说面试了，就是平时也很少用到，估计只有打算删库跑路的人才会去研究相关命令，呵呵。以YXD 当年26岁的年龄，我不相信他懂这个，所以我们就正常推演吧，人家就是fork .NET.Core这个repo然后赶紧找了Github的人断开项目，这样就可以名正言顺的宣传自己的功德，大致就是他自己千辛万苦在.net core出来没多久就让npoi支持了.net core，原作者不愿意改，他才勉为其难改的一把，真的不容易啊！真的不容易啊！真的不容易啊！（各位吃瓜群众是不是发现剧本对上了）。

C. 怂恿社区里的人替他干活，把NPOI.Core缺失的部分从tonyqus/npoi的里面抠出来，整合进去。

NPOI.Core其实是在2016年9月首次commit，我估算他实际引用的代码可能至少在2016年6-7月左右的NPOI代码。那时候antony还忙着在帮忙迁移XSSF streaming的代码，所以这部分代码是没有的。

但请注意，YXD的角色仍然是上帝，不干活的！是不是和各位吃瓜群众公司的一些领导有点像，只动嘴，不动手！在公司里你们不爽不能说，但社区里这种角色可能更像过街老鼠了，哈哈哈。证据请看下面两个PR
NPOI Streaming-pr from SayHelloBriggs
https://github.com/dotnetcore/NPOI/pull/46

这个代码和NPOI的一摸一样，痕迹很严重，我不相信在没有工具软件的帮助下，两个.net开发从java迁移到.net的代码会是一模一样的，你们可以去拉NPOI Tag 2.2.1，用winmerge比一下就知道了。

HWPF PR from RockNHawk
|https://github.com/dotnetcore/NPOI/pull/91

HWPF PR一直没有merge进去是有原因的，这帮小朋友不知道HWPF的代码即使在java poi的代码里也不是不太推荐使用的，里面有故事（反正我确定他们是不知道的），但我不想在这里说。反正我是一直不想把他从scatchpad目录里面挪出来的，维护难度太大，成本太高。我总结为无知所以无畏。

D. YXD在dotnetcore/npoi的实际贡献

原来我不想这么说的，但既然YXD敢在commit comment里面写，我就敢翻译

1. update ReadMe.md - 更新ReadMe (很多次，占大部分commits)
2. clean up code - 清理代码
3. rename xxxx - 重命名XXX
4. add and fix test - 增加并修复测试
5. format code - 格式化代码
6. merge PR - 合并Pull Request

各位吃瓜群众是不是发现有点奇怪，咦，这哥们怎么不修bug？我告诉你为什么，人家是项目经理和推广人员，不需要写代码，懂了吗？