# Two-Stage Calibrated Product Gate — 两段校准产品关口

## 中文

**是什么**：一套给独立开发者和 agent 团队的产品放行方法。先过构想量级关，再模拟真人、去名盲评校准分数，用双段门决定能不能上架：上市前 75 分才可上架，上市后真人累积再做到 95 分（数字可自设）。

**解决什么痛点**：内部打分必然膨胀——自评 95、外部盲评 70 多是常态；窄构想做得再精也救不回来；缺真人反馈被当停工理由；降门被拒绝后换个说法再呈。本方法逐条堵：立项先与头部盲比量级，差一档否决；缺真人先模拟贴近真人，不停工；三锚去名盲评校准后再宣称分数；免费产品同走双门；拒绝降门跨聊天有效。

**怎么用**：把 `SKILL.md` 放进 agent 的 skill 目录。立项、呈交、上架、提交前触发。75/95 是默认示例，换成你自己的分数线即可，方法不变。

**示例**：内部自评 95.3 的产品，去名盲评 73.9，头部锚点远在上方。结论不是「降线」，是量表未校准：重建量表计入市场证据，报差距继续修，75 上市前门过了也只报过了上市前门。

## English

**What it is**: A release-gate method for indie developers and agent
teams. Conception-scale check first, then simulated users, de-named
blind calibration, and a dual gate: list at 75 pre-launch, earn 95
after real users accumulate (set your own numbers).

**The pain it solves**: Internal scores inflate — self-rated 95,
externally blind-scored in the 70s. A narrow conception polished hard
still loses. Missing real users becomes a stop-work excuse. A refused
gate-lowering returns under new names. This method blocks each one:
blind-compare conception scale against head works before building, a
tier gap vetoes; simulate close to real users instead of stopping;
three-anchor de-named blind scoring before any score claim; free
products walk the same dual gate; a refused lowering holds everywhere.

**How to use**: Drop `SKILL.md` into your agent's skills directory.
Trigger it before building, presenting, listing, or submitting. 75/95
are defaults — substitute your own line; the method stays.

**Example**: A product self-scored 95.3 blind-scores 73.9 de-named, with
the head anchor far above. The conclusion is not "lower the line" but
"the rubric is uncalibrated": rebuild it to count market evidence,
report the gap, keep fixing — and passing the 75 pre-launch gate is
reported as exactly that, never as 95.

## License

MIT. Feedback welcome via issues — especially calibration cases where
your internal score and blind score diverged, and what closed the gap.
