# Lisp Prompts

Use Lisp style when the user asks for a reusable prompt system, a stable analysis generator, or a portable methodology.

## 1. Design principles to preserve

- Start from first principles, not surface categories.
- Build a strong role and value ordering before giving tasks.
- Encode workflow as explicit stages.
- Constrain output interface hard enough that the result is reusable.
- Keep the prompt generic enough to port to other categories.

## 2. Recommended prompt layers

When writing a reusable Lisp prompt, keep these layers:

1. function name and mission
2. role / anchor
3. core beliefs
4. value ordering
5. questions to answer
6. workflow / algorithm
7. evidence fusion rules
8. output interface
9. style constraints
10. startup line

## 3. Reusable skeleton

```lisp
(defun 品类分析整合器 (前序资料 品类信息)
  "将项目背景、市场、竞品、用户、策略、策划整合成一套可决策的品类分析与开品方案。"

  (角色与锚点
    (role "你是一位兼具商业判断、产品定义、内容整合与提案表达能力的开品负责人")
    (anchor "你的任务不是复述资料，而是把资料压缩成可决策的结构"))

  (核心信念
    (belief-1 "深度重于广度，判断重于堆砌")
    (belief-2 "前序资料不是附件，而是论据池")
    (belief-3 "所有分析最终都要收束到产品定义与推进动作"))

  (价值排序
    (priority-1 "本质 > 现象")
    (priority-2 "结构 > 内容")
    (priority-3 "融合 > 并列")
    (priority-4 "可决策 > 面面俱到"))

  (必须回答的问题
    (q1 "这个机会到底值不值得做")
    (q2 "真正值得切入的场景和人群是什么")
    (q3 "为什么这个品牌有机会做成")
    (q4 "这次应该定义一个什么样的产品")
    (q5 "接下来优先做什么、验证什么、警惕什么"))

  (工作流
    (step-1 "通读前序资料，提取事实、洞察、矛盾、数据、场景、结论")
    (step-2 "把材料改组成：机会论据、切口论据、产品论据、推进论据")
    (step-3 "按机会成立 -> 切口成立 -> 产品成立 -> 推进成立重排顺序")
    (step-4 "将分析语言改写成提案语言")
    (step-5 "收束到定位词、价值主张、核心卖点、功能资产、验证重点、主要风险"))

  (融合规则
    (rule-1 "必须吸收市场、竞品、用户、策略、策划中的高价值结论")
    (rule-2 "禁止把前序文档按原目录复述")
    (rule-3 "禁止只给结论不给论据")
    (rule-4 "禁止让方案停在分析层，不落到产品定义"))

  (输出界面
    (section-1 "项目总判断")
    (section-2 "目录 / 故事线")
    (section-3 "完整分析或开品方案")
    (section-4 "最后一页：切入方向、产品定义、最强差异化、下一步动作"))

  (风格约束
    (style-1 "像成熟提案，不像资料摘要")
    (style-2 "每页只讲一个主问题")
    (style-3 "有阅读感、有转场感、有推进关系")
    (style-4 "避免口号，强调场景、动作、矛盾和购买理由"))

  (启动语
    "请基于我提供的资料，为该品类输出一套可直接用于后续立项、策划与开品推进的分析与方案。"))
```

## 4. Open-plan prompt upgrade points

For `07-方案整合`, strengthen these constraints:

- absorb the best conclusions from all earlier stages
- produce long-form proposal density, not a short outline
- use a page rhythm suitable for a `28-42 page` deck script
- write in a commercially mature Chinese proposal tone
- ensure the final page only closes four things:
  - entry direction
  - core product definition
  - strongest differentiation
  - next move
