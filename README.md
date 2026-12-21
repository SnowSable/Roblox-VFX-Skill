# KyronixStudiosVFX

Build Roblox effects from text, images or video. Browse the **VFX Vault** for editable examples, then preview the motion in Blender and test the result in Roblox Studio.

## Get started

1. Put **VFX Vault** on your Desktop **VFX VAULT IS IN OUR DISCORD SERVER!!! (LINKED IN THE TOP RIGHT)**. Open its **VFX** folder in Obsidian and start with **Getting started**.
2. Keep this folder together. Use Python 3.11+, Blender, FFmpeg and Roblox Studio. From this folder run the commands below.
3. Ask Codex to use `$kyronixstudiosvfx` and describe what happens before, during and after the hit.

```powershell
python -m pip install -r requirements.txt
python -I kit/forge.py status
```

## Try a request

> /shot A demon hand rises in front of the player and fires a tight crimson beam with a white core and sharp black edges. Keep the camera still.

> /weapon Rain twelve obsidian blades in three waves. Mark each landing before impact.

| Shortcut | Use it for |
| --- | --- |
| `/shot` | Focused player or summoned hand blasts |
| `/particles` | Particle motion and layering from footage |
| `/weapon` | Summoned weapons, volleys and orbiting props |
| `/study` or `/replicate` | Break down a clip or build from it |
| `/compare`, `/fix`, `/optimise` | Check timing, refine a phase or compare device costs |

These are prompt shortcuts. Add them after the skill name if your chat app intercepts them.

## Choose a profile

Use **high** for detailed builds, **desktop** for everyday play, **mobile** or **low_mobile** for lighter effects and **cinematic** for showcase renders. Profile controls cost. Use `build --fit` to trim repeated decorations in a separate build. Describe scale and style separately.

[More prompts](PROMPTS.md) · [Vault and setup](knowledge/vault.md) · [Studio testing](knowledge/studio.md) · [Credits and licensing](CREDITS.md)
