### 前端笔记
#### 1. 动态创建标签下each激活
```JS
$(function () {
        //选项卡切换事件
        $(".tab .menus").on("mouseover", 'li', function () {
            $('.tab .menus li').each(function () {
                $('.tab .menus li').mouseover(function () {
                    $('.tab .menus li').removeClass('bg');
                    $(this).addClass('bg');
                    var index = $(this).index();
                    $('.tab .scroll').css('margin-top', -index * 800 + 'px');

                })
            })
        })

    })

```