# voice-clone-dubbing-skill

用本人样本克隆音色给现成视频重新配音的完整流程：fish.audio 免费克隆（须 Public、用完删除）、逐句合成防音色漂移、逐句对位原时间轴、50 句音色一致性排查（log-mel 距离/F0）离群重合成多 take 挑最低、交付前自排查不交客户挑。

## Usage

把 `SKILL.md` 和 `skill.yaml` 放进 Muse 的 `~/workspace/custom-skills/voice-clone-dubbing-skill/`，之后克隆配音任务会自动按此流程执行。

## Key lessons

- 整段合成会在段边界变声，必须逐句单独合成。
- fish.audio 免费版单次合成上限 500 字节，克隆音色只能公开，用完立刻删除。
- 交付前逐句声纹排查，离群句重合成、多 take 挑距离最低的。
