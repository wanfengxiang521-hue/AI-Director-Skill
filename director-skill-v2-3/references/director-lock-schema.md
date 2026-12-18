# DIRECTOR_LOCK v1 输出合同

输出只描述导演决策，不写任何模型的最终提示词。`DIRECTOR_LOCK v1` 是合同族名称，`version` 记录兼容版本。使用 Markdown 表格或 YAML 均可，但字段不得省略。

[顶层](#顶层) · [每镜字段](#每镜字段) · [最终对账](#最终对账) · [分秒摄影与交接](#分秒摄影与交接)

## 顶层

```yaml
DIRECTOR_LOCK:
  contract_family: "DIRECTOR_LOCK v1"
  version: "1.3"
  schema_variant: "codex-director-lock"
  commercial_contract: {applicable: false, reason: "非商业任务"}
  director_lock_id: ""
  project:
    title: ""
    target_duration: 0.0
    aspect_ratio: ""
    frame_rate_assumption: ""
  SCRIPT_LOCK:
    script_lock_id: ""
    immutable_plot_facts: []
    immutable_relationships: []
    immutable_dialogue_meaning: []
    immutable_event_order: []
    must_keep: []
    must_avoid: []
  director_book:
    audience_state_A: ""
    audience_state_B: ""
    visual_thesis: ""
    primary_visual_anchor:
      object_or_event: ""
      entry: ""
      evolution: ""
      endpoint: ""
    physical_verb: ""
    spatial_system: ""
    visual_rule: ""
    selected_methods: []
    performance_register: ""
    camera_grammar: ""
    lighting_logic: ""
    sound_logic: ""
    editing_logic: ""
    mute_view_contract:
      verdict: pass|partial|fail
      visible_core_message: ""
      sound_only_information: []
      repair_required: []
  continuity_invariants: []
  reference_registry: []
  shots: []
  total_timing_check: {}
  resource_dependencies: []
  transfer_limits: []
  unresolved_risks: []
  lock_status: locked|blocked
```

### `ONE_LINE_INTENT` 可选扩展

仅当输入是尚未锁定完整剧情的一句话意义、主题或创作命题，且导演需要把该命题交接为正式锁时，在已有 `director_book` 下补充以下字段；顶层合同族、`version: "1.3"`、`schema_variant`、原有字段及每镜结构不变。这四个字段不属于 `LOCKED_SCRIPT`、`SHOT_BRIEF` 或简单执行任务的必填合同；一句话已经锁定事件和结局时，仍按事实锁执行，不能借扩展补写原因或改写结局。

```yaml
director_book:
  one_line_intent:
    original_sentence: "用户原句与其中已锁定的事实"
    central_proposition: "导演对原意的释义，不替换原意"
    subject: "给定主体、明确标注的导演提案，或未知"
    desire: "可观察的当下目标，缺依据时为未知/未指定"
    resistance: "可见阻力，缺依据时为未知/未指定"
    cost: "获授权的可观察取舍；否则为未知/未指定"
    meaning_guardrail: "不可改的意义、事实及产品/商业主张边界"
    director_freedom: "获授权提案的人物、场景、事件及执行范围"
  final_proof_image: "可停住的终态画面与可确认关系；声音主导时注明所依赖的已发生声音"
  behavior_vocabulary: "围绕主锚点的可观察动作、保持/允许变化的边界及状态差异"
  information_permission: "观众与人物分别能确认、仍未知的事，以及权限改变的可观察时点；无人物时注明不适用"
```

`audience_state_A/B` 与 `primary_visual_anchor` 继续使用原字段；扩展只承载一句话构思所需的意义、终态、行为和认知决定，不复制逐镜动作或创建新合同版本。缺依据的动机、前史、关系或代价保持未知；导演提案须与用户事实分开。已锁定的 `SCRIPT_LOCK`、产品真值和商业证明要求优先于提案。

向 `$prompt-skill-v3-2` 交接时，编译器按目标模型语法完整传递导演决定，不能替换 `central_proposition`、`final_proof_image`、`behavior_vocabulary` 的保持/变化边界、`information_permission` 的知情顺序或任何锁定事实；不能自行补齐缺失的导演决定。扩展与原有镜头、声音、静音或事实锁冲突时退回导演层修正，不由编译器裁决。

## 每镜字段

```yaml
- shot_id: "S01"
  program_time: {in: 0.0, out: 0.0, duration: 0.0}
  story_function: ""
  audience_delta: ""
  audience_state_in: ""
  audience_state_out: ""
  visual_anchor: {object_or_event: "", meaning: "", reveal: "", evolution: "", endpoint: ""}
  expression_design: {task: "", mode: "", target: "", carrier: "", shared_relation: "", visible_mapping: "", intended_reading: "", alternative_reading: "", claim_boundary: ""}
  dramatic_beat: ""
  performance:
    objective: ""
    obstacle: ""
    tactic: ""
    trigger: ""
    listening_reaction: ""
    playable_behavior: ""
    state_in: ""
    state_out: ""
  blocking:
    start: ""
    motion: ""
    end: ""
    eyeline: ""
    distance_power_change: ""
  camera:
    shot_size: ""
    lens_and_distance: ""
    height_angle: ""
    position_orientation: ""
    composition_depth: ""
    focus_subject_and_transition: ""
    movement_reason: ""
    start_trigger: ""
    path: ""
    speed_phase: ""
    endpoint: ""
  lighting: {source: "", direction: "", information_change: "", endpoint: ""}
  sound: {bed: "", synced: [], silence: "", bridge: ""}
  dialogue: {speaker: "", exact_text: "", delivery: "", lip_sync_required: false}
  edit: {cut_motivation: "", transition_in: "", transition_out: ""}
  continuity: {screen_direction: "", prop_state: "", wardrobe_state: "", inherited: []}
  mute_view_test: {verdict: pass|partial|fail, visible_message: "", missing_without_sound: []}
  resource_dependencies: []
  transfer_limits: []
  timing: {}
  generation_units:
    - unit_id: "S01-U1"
      shot_ids: ["S01"]
      scope: ""
      duration_target: 0.0
      start_state: ""
      current_action: ""
      endpoint: ""
      completed_beats: []
      reserved_beats: []
      do_not_show: []
      actor_track: {duration: 0.0, evidence: ""}
      dialogue_track: {duration: 0.0, evidence: ""}
      camera_track: {duration: 0.0, evidence: ""}
      sound_track: {duration: 0.0, evidence: ""}
      serial_transitions: []
      timing_evidence: {t_min: 0.0, fit: pass|blocked}
      blocking_contract: {}
      camera_contract: {}
      sound_contract: {}
      dialogue_contract: {}
      references_needed: []
      allowed_changes: []
      preservation_locks: []
      risks: []
```

## 最终对账

```yaml
total_timing_check:
  shot_count: 0
  generation_unit_count: 0
  performance_beat_count: 0
  planned_total: 0.0
  target_total: 0.0
  gaps: []
  overlaps: []
  overloaded_shots: []
  dialogue_evidence: ""
```

三个数量不得互相替代。一个生成单元可以服务一个镜头，也可以在导演明确许可时为若干相邻镜头提供连续素材，所以必须用 `shot_ids` 明示归属。`lock_status: locked` 只在时间轴连续、每镜满足最低时长、剧情事实未变、所有生成单元都有 `start_state → current_action → endpoint`、四条时间轨与串行转换证据、主视觉锚点有明确终态、静音测试有真实结论时使用。

## 分秒摄影与交接

保持原有 1.3 字段名、类型和层级。用已有字段标注同一组时点，不新建平行的正式合同。

- `camera.shot_size` 写起幅与落幅的主体、范围及景别，中途变化标时点。`path` 写运镜名称、方向和幅度，`start_trigger` 写触发动作与时间，`speed_phase` 写启动、运行、减速与停稳区间，`endpoint` 写落幅。固定时明确 STATIC 和保持范围。
- `focus_subject_and_transition` 标焦点起止对象、触发与时间。与 `blocking`、`dialogue`、`sound`、`edit` 共用时间基准。未测数值标建议。
- 对应生成单元在 `camera_contract` 保留该段的景别、运镜及焦点决定。分段时说明局部零点对应的全片时码。`camera_track` 记录时长和依据，单独填写秒数不能算摄影决定齐全。
- 人类可读的详细导演稿按 [每镜二十项](blocking-camera.md#每镜二十项) 展开。对应到既有字段时，01–05 来自 `shot_id/program_time`、`story_function/audience_delta`、场景与道具、`blocking.start/end`，06–11 来自 `camera`，12–17 来自 `blocking/performance/dialogue/lighting/sound`，18 同步上述决定与 `timing`，19–20 由 `edit/continuity/mute_view_test` 和风险项确定。全片共享定义按镜落实。序号是可见稿的排版，不增加合同字段。

## 简例

以下为不含具体时长的局部字段示范。按正式合同交接时仍需补齐所有字段与可执行时码。

剧本事实：“她递出辞职信；领导没有接；她把信放在桌上离开。”导演可以决定领导以沉默拖延、她先保持礼貌再停止等待、镜头在两人距离改变时收紧；不得改成领导批准、撕信或追出去。

```yaml
shot_id: S01
story_function: 让递交从请求转为单方面决定
audience_delta: 观众确认她不再等待许可
performance:
  objective: 让对方接收决定
  obstacle: 对方用沉默拒绝承认
  tactic: 从礼貌等待改为结束等待
  trigger: 对方持续不接
  playable_behavior: 保持递出状态，评估后收回等待，把信放下
blocking:
  start: 两人隔桌，信在两人之间
  motion: 她是唯一移动者；领导保持坐姿
  end: 信留在桌面，她退出双方共享空间
camera:
  shot_size: 双人中景到桌上信封特写
  lens_and_distance: 常规透视，机位从桌侧两步外移至桌边，近端对焦距离待实测
  height_angle: 坐姿眼高，行进中逐步俯向桌面
  position_orientation: 桌侧正对两人之间的空隙
  composition_depth: 她在左，领导在右，信封始终在两人之间
  focus_subject_and_transition: 对准伸出的信，落桌时随信下移，移近时持续跟焦
  movement_reason: 留在原地的信明确表明她已作出决定
  start_trigger: 信落桌、手指松开后才向前
  path: 沿桌面中线推进，微俯保持信封居中
  speed_phase: 递信与等待时固定，松手后缓推，接近桌边减速
  endpoint: 信封停在画面中央，离开声仍可听见
```

## 1.3 商业扩展与兼容

保留上述1.2全部字段与嵌套结构，仅增加 `schema_variant` 和 `commercial_contract`。商业、KOC、多资产任务按 [commercial-proof-contract.md](commercial-proof-contract.md) 填写扩展。非商业任务明确 applicable=false 与原因，不要求营销字段。`locked` 表示导演决策就绪，不等于资产已验收、能力已验证、付费已批准或成片已通过。

Hermes 的同名1.3使用不同结构，不能只改版本号：其 immutable_facts→SCRIPT_LOCK、audience_change/visual_thesis→director_book、duration_loads→四轨证据只是迁移线索；缺失 generation_units、镜头时码或声源决定必须由导演层补齐并重新锁定。未知变体不得直接编译。

旧Codex 1.2非商业锁可按原结构直接验证使用；商业、KOC或精确多资产旧锁由导演补齐扩展并重新锁定。不得由编译器填applicable=false跳过真实商业要求。

## 2.1 表达与摄影增量

新导演输出记录expression_design与camera新增三字段，沿用合同1.3的可选扩展机制，不改既有字段含义。直接表达的carrier/shared_relation可标不适用并给原因。STATIC的path写固定、start_trigger写起镜保持、endpoint写实际终框；焦点明确固定或转移。旧锁若已在其他字段明确这些决定可无损映射；缺失关键摄影决定由导演层补齐，编译器不能猜。未生成的静音与表达判断标为预判。

## 2.2 决策衔接（保持结构1.3）

不增加必填字段。表达支点写入 `director_book.visual_thesis` 和每镜 `expression_design.target/shared_relation`；实际关系落到 `blocking`、`camera.movement_reason/composition_depth`、`sound` 与 `edit.cut_motivation`。声音的空间路线可写入 `sound.bed/synced/bridge` 中对应的文字描述。各字段共享同一决定，避免概念说释放、画面却继续压缩而无解释。无人物任务的performance字段注明不适用；稳定画面允许blocking.motion为保持、由声音承担变化。

检查时沿“表达目标→可感知关系→执行决定→预期感受”追溯一次；不能仅检查字段非空。保持prompt-skill已有输入结构与权限，不让编译器补导演决定。
