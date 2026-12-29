# AI Hardware Pre-Flight

Drop-in `CLAUDE.md`, `AGENTS.md`, and MCP configuration for founders and engineers designing PCBs with **Claude Code, Cursor, Codex, or Gemini** (KiCad, Altium, EasyEDA, Eagle, or Python-generated boards).

Pairs your coding agent with the free, open-source hardware engineering calculators, compliance planner, and 12 pre-order checklists from [Westlake Systems](https://westlakesys.com/tools/) over Streamable HTTP MCP (`https://westlakesys.com/mcp`, no API key required).

## Quick start (2 minutes)

### 1. Connect the free Westlake Systems MCP server

**Claude Code CLI:**

```bash
claude mcp add --transport http westlake-systems https://westlakesys.com/mcp
```

**Cursor, Windsurf, VS Code, or Claude Desktop (`mcp.json`):**

```json
{
  "mcpServers": {
    "westlake-systems": {
      "type": "http",
      "url": "https://westlakesys.com/mcp"
    }
  }
}
```

MCP Server Card: [`https://westlakesys.com/.well-known/mcp/server-card.json`](https://westlakesys.com/.well-known/mcp/server-card.json)

### 2. Copy a pre-flight instructions file into your hardware repo

- Using Claude Code? Copy [`CLAUDE.md`](CLAUDE.md) into your repo root (or append its checklist section to your existing `CLAUDE.md`).
- Using Cursor, Codex, Antigravity, or another tool? Copy [`AGENTS.md`](AGENTS.md) into your repo root.

## What the MCP server gives your agent (17 free tools, no auth)

- **11 hardware calculators:** `calculate_battery_life`, `calculate_radio_range`, `calculate_crystal_load_caps`, `calculate_pcb_trace_width`, `calculate_pcb_impedance`, `calculate_ntc_thermistor`, `calculate_voltage_divider`, `calculate_coin_cell_pulse`, `calculate_l_network_match`, `calculate_i2c_pullup`, `calculate_ldo_thermal` (open-source TypeScript math in [Westlake-Systems/hardware-calculators](https://github.com/Westlake-Systems/hardware-calculators)).
- **Compliance planner:** `plan_hardware_compliance` (markets, wireless approvals, battery rules, order of steps).
- **12 engineering checklists (`get_checklist`):** `ai-designed-pcb`, `design-review`, `uwb-design-review`, `antenna-integration`, `usb-c-sink`, `board-bring-up`, `emc-pre-scan`, `compliance-readiness`, `manufacturing-release`, `evt-dvt-pvt`, `choosing-a-contract-manufacturer`, `hiring-a-design-firm` (open-source Markdown in [Westlake-Systems/hardware-checklists](https://github.com/Westlake-Systems/hardware-checklists)).
- **Site search & human review handoff:** `search_westlake_content`, `get_westlake_overview`, `prepare_project_inquiry`, `send_project_inquiry` (requires explicit user confirmation before sending).

## Real-world examples of what survives ERC/DRC and automated AI review

- [Blind review of an AI-designed ESP32-C6 board](https://westlakesys.com/articles/ai-designed-pcb-review-case-study/): cross-chip USB D+ back-feed, worst-case P-FET gate-drive collapse, 7.17 V USB-C hot-plug ringing, MLCC DC-bias loss, and a trace under a BMP581 sensor.
- [Blind review of an AI-designed USB-GPIB adapter](https://westlakesys.com/articles/blind-review-usb-gpib-adapter/): 31 ms watchdog margin, silent TinyUSB buffer drops, 0.05 mm 3D-printed post overlap, and test-coverage blind spots.
- [UWB hardware review case study (two DW3000 boards)](https://westlakesys.com/articles/uwb-hardware-review-case-study/): DW1000-to-DW3210 crystal load caps outside trim range, Qi power pour cutting a 6.5 GHz feed reference plane, under-chip copper in the DW3220 RF-half keep-out, 0.50-lambda AoA phase wrap, and a 7,131 m ranging firmware bug.

## License

MIT. See [LICENSE](LICENSE). Maintained by [Westlake Systems LLC](https://westlakesys.com/).
