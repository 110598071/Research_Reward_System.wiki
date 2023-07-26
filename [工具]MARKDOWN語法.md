
整理一些常用到的markdown語法範例，在寫ISSUE時會使用到，能夠幫助我們更清楚的說明需求~，
hackmd/gitlab/notion都會使用到這個語法，它是個好東西:

1. task(check)list

- [x] Completed task
- [ ] Incomplete task
  - [ ] Sub-task 1
  - [x] Sub-task 2
  - [ ] Sub-task 3

2. table(要空一格)

| 獎項| 1.狀態 | 2.狀態 |
| ------ | ------ | ------ |
| 年輕學者研究獎| N | N |
| 陽光獎助學金獎| N | 未確認 | 
| 講座教授| N | 未確認 |

3. table with checklist

| Task           | Current Status | Finished | 
|----------------|---------------|---------------|
| 方式一(fail) | > 5 hours | - [x] ok?
| 方式二(fail)   | > 5 hours | [x] item1<br/>[ ] item2
| 方式三(ok)   | > 5 hours | <ul><li>- [x] item1</li><li>- [ ] item2</li></ul>
| 方式四(ok)   | > 5 hours | :heavy_check_mark:
| 方式五(ok)   | > 5 hours | :white_check_mark:
| 方式六(ok)   | > 5 hours | :white_large_square: 
| 方式七(ok)   | > 5 hours | :wh



4. 大小
    # A1
    ## A2
    ### A3
    #### A4


5. EMOJI
![image](uploads/4242b7df2cc5175ac37bcc6ea02329a9/image.png)

Ref: 官方文件
https://docs.gitlab.com/ee/user/markdown.html