English Version: https://github.com/ccloli/E-Hentai-Downloader/wiki/E%E2%88%92Hentai-Image-Viewing-Limits

以下数据均为个人测试，所以可能并不准确。

- 对于登录用户，你每天拥有 **5000** 点浏览限额（通常情况下）
  > 请注意，浏览限额的使用是根据你的 IP 地址计算的，如果你正在使用一个公共的 IP 地址，那么你的限额的使用量是所有使用该 IP 地址的所有 E-Hentai 用户。
  > 
  > 你可以通过捐赠至至少 _Bronze Star_ 级别（$20）或购买 _More Pages_ Hath Perk 来提升你的浏览限额。如果你是捐赠用户，或有对应的 Hath Perk（自 2024 年 8 月 26 日起），浏览限额将按照你的账户进行计算，而不是 IP。
  > 
  > 自 2024 年 8 月 26 日起，对基于 IP 计算限额的用户将不再显示额度使用量，仅能看到是否超出限额。当你使用完限额后，你仍可以正常浏览 1280x 的图片而不会有任何错误，但和以往一样，获取原始图片依旧需要消耗 GP。

- 所有的 E-Hentai 网站使用相同的浏览限额系统
  > E-Hentai、Lofi@E-Hentai 以及 ExHentai 使用同一套系统计算你的限额使用量，所以你的限额使用量是以上所有网站使用量的总和。

- 访问图片浏览页（获取图片地址）消耗 **1** 点限额
  > 访问图片浏览页（URL 类似于 `e-hentai.org/s/[图片 ID]/[图册 ID]-[页码]`）将消耗 1 点限额。无论浏览器是否成功下载用于浏览的压缩图片，或者无论这张图片被访问多少次，都不会对你的限额造成任何影响。
  > 
  > 在 2016 年 3 月 3 日和 3 月 13 日的更新中，E-Hentai 分别支持了移动版图像（Lofi images，低分辨率图像）和高分辨率图像，所以限额消耗也会依据图片尺寸进行计算。
  >
  > 自 2023 年 9 月左右起，从原始服务器加载（不走 H@H 节点）的消耗从 5 点提升至 50 点。
  > 
  > - Auto (1280x)：**1** 点（不走 H@H 为 **51** 点）
  > - 980x：**1** 点（不走 H@H 为 **51** 点）
  > - 780x：**1** 点（不走 H@H 为 **51** 点）
  > - 1600x：**3** 点（不走 H@H 为 **53** 点）
  > - 2400x：**5** 点（不走 H@H 为 **55** 点）

- 如果 Source Nexus 已启用且加载的是原始图片，则消耗为上述的分辨率选项的基础消耗 + 每 **0.1 MB** 消耗 **1** 点
  > 附加的基于文件大小的消耗应该和下载原始图片的消耗一致。
  >
  > 在 2023 年 7 月 18 日以前没有附加的文件大小的消耗，只有基于分辨率的基础消耗。

- 访问带有 _**nl**_ 参数的图片浏览页消耗更多限额
  > 访问带有 nl 参数的图片浏览页（即点击浏览页下方的“Click here if the image fails loading”后的地址，URL 类似于 `e-hentai.org/s/[图片 ID]/[图册 ID]-[页码]?nl=[NL 参数]`），意味着将会从 E-Hentai 的原始服务器下载，而不会走 H@H 网络。因此，此时消耗的限额应该 ~~在 6-10 点左右~~ 为上述的基础消耗 + 50 点，具体规则请参考上一节。
  >
  > 自 2023 年 9 月左右起，重新加载图片的消耗从 5 点提升至 50 点，但是 Source Nexus 仍然是 5 点。

- 下载原始图片 **每 0.1 MB** 消耗 **1** 点限额
  > 当访问原始图片的 302 跳转页（URL 类似于 `e-hentai.org/fullimg.php?gid=[GID]&page=[页码]&key=[奇怪的 token]`，这个链接就是浏览页下方的“Download original [X] x [Y] [文件大小] source”这串文字的链接），文件大小每达到 0.1 MB 将消耗 1 点限额（从 2019 年 8 月或稍早前开始使用该标准。在此之前为每 0.2 MB 消耗 1 点限额，且不足 0.2 MB 的部分不计入，而在 2016 年 10 月或更早前是每张图片固定 6 点限额）。举个例子，2 MB 的图片将消耗 20 点，2.1 MB 的图片也消耗 21 点，而 2.05 MB 的图片将同样消耗 21 点。~~您可以查看[这里](https://github.com/ccloli/E-Hentai-Downloader/issues/49)来了解我们的测试详情。~~
  > 
  > 但是只有访问这个跳转页会消耗限额，这意味着，访问最终的图片地址（URL 类似于 `[服务器 IP]/ehg/image.php?...` 或者 `[服务器 IP]/im/...`）将不会消耗限额。所以在 E-Hentai Downloader ~~1.12~~ 1.14 中，当原始图片下载失败后，脚本将访问最终的图片地址进行下载（在旧版本中，脚本将访问之前的跳转页）

- 下载图片文件本身将不会消耗限额
  > 无论浏览器是否成功下载图片文件，或者无论这张图片被访问多少次，都不会对你的限额造成任何影响，限额只会在访问图片页或者从下载原始图片的链接重定向到文件时被计算。

- ~~自 2022 年 6 月 6 日起，如果位于网站的高负载时间段（Peak Hours），下载原始图片将消耗 GP 而不是限额~~  
  ~~自 2022 年 6 月 7 日起，如果位于网站的高负载时间段（Peak Hours），下载 ~~7~~ ~~30~~ 90 天前的 gallery 的原始图片将消耗 GP 而不是限额~~  
  自 2022 年 11 月 25 日起，如果位于网站的高负载时间段（Peak Hours），下载 90 天前的 gallery 的原始图片将消耗 GP 而不是限额
  > 在该时间段内符合条件的 gallery，脚本会在预估消耗后添加 [P] 标记。
  > 
  > 如果在该时间段外下载，且已消耗所有的限额，将自动使用 GP 下载。
  > 
  > GP 的消耗与重置限额的消耗等值，目前预估是每点限额对应 2 GP，如前的一张 2.05 MB 图片将消耗 21 点，那么在高负载时间段或者在没有限额时，应该会消耗 42 GP。
  > 
  > 如果你是捐赠者，则不会消耗 GP。
  > 
  > 简而言之，如果你不是捐赠者，在周一至周六的 14:00 至 20:00 以及周日 05:00 至 20:00（以 UTC 计算），或该时间段外但没有限额的情况下下载 90 天前的 gallery 的原始图片，将一次性预先支付 1000 GP 用于本次与后续下载，直至该额度用完再次预支。
  > 
  > 关于 "Peak Hours" 的定义，请参阅如下的 E-Hentai 的更新日志：
  > 
  > > 2022-06-06
  > >
  > > Using the "Download source image" function will now consume GP during peak hours. "Peak hours" for this purpose is (in UTC) weekdays between 14:00 and 20:00, and weekends between Saturday 14:00 until Sunday 20:00. This will also be used outside of peak hours if the image viewing limit is exhausted.
  > > 
  > > The GP cost is the same as what it would be for resetting the image limit, and also the same as the archiver cost for including it in an archive for a donator.
  > > 
  > > For database health reasons, this function will consume 1000 GP at a time, adding a "hidden" full image quota which is drawn from until it is exhausted.
  >
  > > 2022-06-07
  > >
  > > A couple of minor tweaks to the "Download source image" changes, since it dropped the utilization by a lot more than we needed it to:
  > >
  > > - It no longer applies to galleries posted in the last ~~7~~ 30 days.
  > >
  > > - It no longer applies for donators.
  >
  > > 2022-08-07
  > > 
  > > - Adjusted the "peak hours" used by original image downloading to better match the actual measured peak periods. It is now between 14:00 and 20:00 UTC Monday-Saturday, and between 05:00 and 20:00 UTC on Sundays.
  >
  > > 2022-11-25
  > > 
  > > - One of two new image servers that replace the current oldest image server is now live. (The second one will probably go live in about a month.)
  > > 
  > > - Increased the cutoff for how old a gallery has to be before it charges GP for original file downloads during peak hours from 30 days to 90 days.

- 下载 1 年前的 gallery 的原始图片将消耗 GP
  > 对符合条件的 gallery，脚本会在预估消耗后添加 [A] 标记。
  > 
  > 2023-07-07
  >
  > - Galleries posted more than 1 year ago now always require GP to use the "download original image" links. As before, galleries uploaded 3-12 months ago can still use this function with the image quota outside of peak hours, while galleries uploaded less than 3 months ago can do this even during peak hours.
  >
  >   (This still doesn't apply to donators, whose image limits are tied to account rather than IP address and thus cannot be "refreshed" just by switching IP)


- 如果你没有足够的 GP，将自动转换 credit 为 GP
  > 2023-07-11
  >
  > - The archiver now always charges downloads in GP.
  >
  > - The archiver and full image downloads now both auto-convert Credits to GP using the "High" rate from the last 24 hours in the exchange if you have a Credit balance but insufficient GP. (In other words, you can still usually eke out a 1-2% better rate by converting manually, but doing so is no longer essential.)
  >
  > - The amount of free daily credits for visiting EH was increased.
  >
  > 2023-07-13
  >
  > - The image limit reset function on the Home page now also always charges GP and uses the new auto-converting function.

- 限额的已使用量每分钟恢复 ~~**3**~~ **9** 点（视服务器负载）

- 对于基于账户计算图片限额的用户，可以在 https://e-hentai.org/home.php 查看使用情况；对于基于 IP 计算的用户，只能查看是否超出了图片限额（自 2024 年 8 月 26 日起）

- 你可以花费 GP 或 Credit 来重置浏览限额，或者对于基于 IP 计算图片限额的用户，可以花费 20k GP 来解锁 24 小时的基于账户计算的图片限额（自 2024 年 8 月 26 日起）