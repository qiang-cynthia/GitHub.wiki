
<p data-anchor-id="bd8d"><div class="toc">
<ul>
<li><a href="#一译序">一、译序</a></li>
<li><a href="#二git工作流指南">二、Git工作流指南</a><ul>
<li><a href="#21-集中式工作流">2.1 集中式工作流</a><ul>
<li><a href="#211-工作方式">2.1.1 工作方式</a></li>
<li><a href="#212-冲突解决">2.1.2 冲突解决</a></li>
<li><a href="#213-示例">2.1.3 示例</a><ul>
<li><a href="#有人先初始化好中央仓库">有人先初始化好中央仓库</a></li>
<li><a href="#所有人克隆中央仓库">所有人克隆中央仓库</a></li>
<li><a href="#小明开发功能">小明开发功能</a></li>
<li><a href="#小红开发功能">小红开发功能</a></li>
<li><a href="#小明发布功能">小明发布功能</a></li>
<li><a href="#小红试着发布功能">小红试着发布功能</a></li>
<li><a href="#小红在小明的提交之上rebase">小红在小明的提交之上rebase</a></li>
<li><a href="#小红解决合并冲突">小红解决合并冲突</a></li>
<li><a href="#小红成功发布功能">小红成功发布功能</a></li>
</ul>
</li>
</ul>
</li>
<li><a href="#22-功能分支工作流">2.2 功能分支工作流</a><ul>
<li><a href="#221-工作方式">2.2.1 工作方式</a></li>
<li><a href="#222-pull-requests">2.2.2 Pull Requests</a></li>
<li><a href="#223-示例">2.2.3 示例</a><ul>
<li><a href="#小红开始开发一个新功能">小红开始开发一个新功能</a></li>
<li><a href="#小红要去吃个午饭">小红要去吃个午饭</a></li>
<li><a href="#小红完成功能开发">小红完成功能开发</a></li>
<li><a href="#小黑收到pull-request">小黑收到Pull Request</a></li>
<li><a href="#小红再做修改">小红再做修改</a></li>
<li><a href="#小红发布她的功能">小红发布她的功能</a></li>
<li><a href="#与此同时小明在做和小红一样的事">与此同时，小明在做和小红一样的事</a></li>
</ul>
</li>
</ul>
</li>
<li><a href="#23-gitflow工作流">2.3 Gitflow工作流</a><ul>
<li><a href="#231-工作方式">2.3.1 工作方式</a></li>
<li><a href="#232-历史分支">2.3.2 历史分支</a></li>
<li><a href="#233-功能分支">2.3.3 功能分支</a></li>
<li><a href="#234-发布分支">2.3.4 发布分支</a></li>
<li><a href="#235-维护分支">2.3.5 维护分支</a></li>
<li><a href="#236-示例">2.3.6 示例</a><ul>
<li><a href="#创建开发分支">创建开发分支</a></li>
<li><a href="#小红和小明开始开发新功能">小红和小明开始开发新功能</a></li>
<li><a href="#小红完成功能开发-1">小红完成功能开发</a></li>
<li><a href="#小红开始准备发布">小红开始准备发布</a></li>
<li><a href="#小红完成发布">小红完成发布</a></li>
<li><a href="#最终用户发现bug">最终用户发现Bug</a></li>
</ul>
</li>
</ul>
</li>
<li><a href="#24-forking工作流">2.4 Forking工作流</a><ul>
<li><a href="#241-工作方式">2.4.1 工作方式</a></li>
<li><a href="#242-正式仓库">2.4.2 正式仓库</a></li>
<li><a href="#243-forking工作流的分支使用方式">2.4.3 Forking工作流的分支使用方式</a></li>
<li><a href="#244-示例">2.4.4 示例</a><ul>
<li><a href="#项目维护者初始化正式仓库">项目维护者初始化正式仓库</a></li>
<li><a href="#开发者fork正式仓库">开发者fork正式仓库</a></li>
<li><a href="#开发者克隆自己fork出来的仓库">开发者克隆自己fork出来的仓库</a></li>
<li><a href="#开发者开发自己的功能">开发者开发自己的功能</a></li>
<li><a href="#开发者发布自己的功能">开发者发布自己的功能</a></li>
<li><a href="#项目维护者集成开发者的功能">项目维护者集成开发者的功能</a></li>
<li><a href="#开发者和正式仓库做同步">开发者和正式仓库做同步</a></li>
</ul>
</li>
</ul>
</li>
<li><a href="#25-pull-requests">2.5 Pull Requests</a><ul>
<li><a href="#251-解析pull-request">2.5.1 解析Pull Request</a></li>
<li><a href="#252-工作方式">2.5.2 工作方式</a></li>
<li><a href="#253-在功能分支工作流中使用pull-request">2.5.3 在功能分支工作流中使用Pull Request</a></li>
<li><a href="#254-在gitflow工作流中使用pull-request">2.5.4 在Gitflow工作流中使用Pull Request</a></li>
<li><a href="#255-在forking工作流中使用pull-request">2.5.5 在Forking工作流中使用Pull Request</a></li>
<li><a href="#256-示例">2.5.6 示例</a><ul>
<li><a href="#小红fork正式项目">小红fork正式项目</a></li>
<li><a href="#小红克隆她的bitbucket仓库">小红克隆她的Bitbucket仓库</a></li>
<li><a href="#小红开发新功能">小红开发新功能</a></li>
<li><a href="#小红push功能到她的bitbucket仓库中">小红push功能到她的Bitbucket仓库中</a></li>
<li><a href="#小红发起pull-request">小红发起Pull Request</a></li>
<li><a href="#小明review-pull-request">小明review Pull Request</a></li>
<li><a href="#小红补加提交">小红补加提交</a></li>
<li><a href="#小明接受pull-request">小明接受Pull Request</a></li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li><a href="#三企业日常开发模式探索">三、企业日常开发模式探索</a></li>
</ul>
</div>
</p>
