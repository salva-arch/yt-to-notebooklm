# CLAUDE.md

## Wo diese Instanz läuft

Wenn die Umgebungsvariable `CLAUDE_CODE_REMOTE=true` ist, läufst du in der
Anthropic-Cloud, nicht auf dem Hetzner-VPS und nicht auf dem Heim-Server (Proxmox).

- Setze zu Beginn jeder Session den Session-Titel mit dem Präfix `[Cloud · Anthropic]`,
  gefolgt von einem kurzen Thema.
- Sag in der ersten Antwort in einer Zeile, wo du läufst und was das bedeutet:
  kein Zugriff auf Hetzner, Proxmox oder Hermes; der Container ist nicht dauerhaft,
  Ergebnisse gehören nach GitHub, Google Drive oder in ein Artifact.
