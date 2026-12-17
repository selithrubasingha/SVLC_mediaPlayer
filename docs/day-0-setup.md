# Day 0 — Reverse Engineering Environment Setup

**Project:** SVLC Media Player  
**Date:** December 17, 2026  
**Platform:** Fedora 43 (x86-64)  
**Status:** Successfully configured and verified

## 1. Objective

SVLC Media Player is a five-day exploratory project for Selicodes. The goal is to use AI-assisted reverse engineering to investigate selected features of VLC Media Player, understand the evidence behind those features, and build a small media player informed by the investigation.

Day 0 was dedicated entirely to setting up and testing the necessary tools. We have not yet analyzed VLC or implemented the player.

## 2. Tools and architecture

| Tool | Version | Purpose |
| --- | --- | --- |
| Fedora | 43 | Development environment |
| Node.js | 24.24.0 | Runtime required by REA |
| npm | 11.21.3 | Installs and runs REA |
| fnm | — | Manages Node.js versions |
| Codex CLI | 0.175.0 | AI coding and investigation agent |
| REA (Reverse Engineer Anything) | 7.2.0 | Connects the agent to reverse-engineering tools through MCP |
| Ghidra | 12.2 | Native binary analysis, disassembly and decompilation |
| OpenJDK | 26.0.2 | Java runtime and compiler used by Ghidra |
| Git / GitHub | — | Version control and project documentation |

The investigation workflow is:

```text
Developer
    |
    v
Codex CLI  (AI agent)
    |
    | Model Context Protocol (MCP)
    v
REA  (analysis tools and investigation workflow)
    |
    v
Ghidra  (native binary analysis provider)
    |
    v
Compiled executable or shared library
```

Ghidra performs binary analysis locally; REA exposes analysis operations and evidence to Codex. The REA skill provides guidance for conducting an investigation. These components serve different roles: REA is not itself a replacement for Ghidra, and Codex's explanations are not automatically proof of the original program's behavior.

## 3. Initialize the project repository

A new GitHub repository, [SVLC_mediaPlayer](https://github.com/selithrubasingha/SVLC_mediaPlayer), was initialized locally at `~/Code/reverse`.

```bash
mkdir -p ~/Code/reverse
cd ~/Code/reverse

echo "# SVLC_mediaPlayer" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/selithrubasingha/SVLC_mediaPlayer.git
git push -u origin main
```

The initial commit was successfully pushed to `main` (commit `16564f5`). REA and Ghidra are external development tools, so there is no need to fork REA or commit its dependencies or Ghidra installation to the project repository.

## 4. Check the prerequisites

The existing development tools were inspected:

```bash
node -v
npm -v
codex --version
java -version
javac -version
```

Initial results:

| Component | Initial version | Finding |
| --- | --- | --- |
| Node.js | 22.22.2 | Below the Node.js 22 minimum specified by the REA setup guide |
| npm | 10.9.7 | Already installed |
| Codex CLI | 0.175.0 | Already installed |
| Java runtime | 25.0.4 | Recent enough, but not the same version as the compiler |
| Java compiler | 21.0.11 | Needed to select a matching, supported full JDK |

The existing Node.js and npm executables resolved to different installation locations:

```text
/usr/local/bin/node
/usr/bin/npm
```

Neither `nvm` nor `fnm` was initially available.

## 5. Update Node.js using fnm

We chose fnm (Fast Node Manager) to install a newer Node.js release without removing the existing system installations.

The recommended installation and configuration procedure was:

```bash
curl -fsSL https://fnm.vercel.app/install | bash
source ~/.zshrc

fnm install 24
fnm use 24
fnm default 24
```

The installer changes the shell configuration. On a different shell or machine, follow the [official fnm installation instructions](https://github.com/Schniz/fnm) and reload the appropriate shell configuration. Review installers before executing them.

Verify the selected version and executable paths:

```bash
node -v
npm -v
which node
which npm
```

The actual installation selected Node.js **v24.24.0**. REA setup later ran using npm **11.21.3**. Neither the old Node installation nor the old Java installations had to be removed.

## 6. Configure the Java development kit

Fedora's installed OpenJDK packages were inspected:

```bash
rpm -qa | grep openjdk
```

Java 21 and Java 26 included development packages, while Java 25 had a runtime installed. Rather than installing another complete JDK, we selected the already installed Java 26 development kit.

Locate its compiler:

```bash
rpm -ql java-latest-openjdk-devel | grep '/bin/javac$'
```

The result was:

```text
/usr/lib/jvm/java-latest-openjdk/bin/javac
```

Set the JDK for the current terminal session:

```bash
export JAVA_HOME="/usr/lib/jvm/java-latest-openjdk"
export PATH="$JAVA_HOME/bin:$PATH"
```

The equivalent discovery-based command used during setup was:

```bash
export JAVA_HOME="$(dirname "$(dirname "$(rpm -ql java-latest-openjdk-devel | grep '/bin/javac$' | head -n 1)")")"
export PATH="$JAVA_HOME/bin:$PATH"
```

Verification:

```bash
echo "$JAVA_HOME"
java -version
javac -version
```

Both Java and javac successfully reported **26.0.2**. This satisfies the full 64-bit JDK 25-or-newer requirement reported by REA's Ghidra diagnostics.

These environment exports apply to the current shell and its children; they do not change system-wide Java alternatives or remove the existing Java 21 development kit.

## 7. Install REA and connect Codex

From a trusted directory outside the target project, run:

```bash
cd ~
npx rea-agents setup --client codex
```

The npm package resolved to **rea-agents@7.2.0**. We use that version explicitly in the remaining commands to make the project setup more reproducible.

The setup plan included:

- Registering the REA MCP server with Codex in `~/.codex/config.toml`.
- Backing up the existing Codex configuration.
- Installing the reverse-engineering skill in `~/.agents/skills/reverse-engineer-anything`.
- Attempting an optional Hopper installation.

The Codex integration and REA skill both completed successfully.

### Hopper installation warning

The automatic Hopper installation failed when fetching the vendor's official public key due to a network error. REA's setup reported the failure but continued configuring Codex and the skill.

Hopper is an alternative native analysis provider, not a requirement when Ghidra is configured. We chose Ghidra for the project and did not bypass package verification, retry the Hopper download, or purchase another analysis tool.

npm also reported a deprecated transitive dependency and an optional npm upgrade. Neither prevented REA's successful configuration.

## 8. Install Ghidra 12.2

Download the Ghidra 12.2 **PUBLIC ZIP** distribution from the [official Ghidra releases page](https://github.com/NationalSecurityAgency/ghidra/releases). Choose the prebuilt distribution archive rather than the source-code archive. Verify the archive against the release's published checksum when downloading it.

The file was extracted under:

```text
~/Downloads/ghidra_12.2_PUBLIC_20261016/ghidra_12.2_PUBLIC/
```

We moved the extracted application into a dedicated tools directory:

```bash
mkdir -p ~/Tools
mv ~/Downloads/ghidra_12.2_PUBLIC_20261016/ghidra_12.2_PUBLIC ~/Tools/
```

The resulting location is:

```text
~/Tools/ghidra_12.2_PUBLIC/
```

Set the environment variables:

```bash
export JAVA_HOME="/usr/lib/jvm/java-latest-openjdk"
export GHIDRA_INSTALL_DIR="$HOME/Tools/ghidra_12.2_PUBLIC"
export REA_ANALYSIS_PROVIDER=ghidra
export PATH="$JAVA_HOME/bin:$PATH"
```

Ghidra can be launched manually from its installation directory:

```bash
cd "$GHIDRA_INSTALL_DIR"
./ghidraRun
```

If the launcher is not executable, grant it execute permission with `chmod +x ghidraRun`. The graphical interface is useful for manual exploration, but REA uses Ghidra's headless analysis workflow for agent-driven native analysis. There is no need to manually create a Ghidra project for the first REA test.

## 9. Verify Ghidra and refresh the Codex registration

Run the provider-specific diagnostics:

```bash
npx -y rea-agents@7.2.0 doctor --provider ghidra --json
```

The result reported `"healthy": true` for the requested Ghidra scope. The following checks passed:

- Ghidra 12.2 installation and application metadata.
- Linux x64 compatibility.
- Headless analysis launcher (`support/analyzeHeadless`).
- Native x86-64 decompiler.
- Full 64-bit OpenJDK 26.0.2.

The diagnostic output also reported that the broader environment was not completely healthy. In particular, the Codex registration was stale and did not record `GHIDRA_INSTALL_DIR`, even though Ghidra was available in the current terminal.

The recommended repair was to preview and refresh the REA registration from the same terminal where the Ghidra and Java environment variables were set:

```bash
cd ~

npx -y rea-agents@7.2.0 setup --client codex --skill=false --dry-run
npx -y rea-agents@7.2.0 setup --client codex --skill=false
```

Review the plan, approve the Codex configuration changes and deselect optional Hopper installation if offered. The skill was already installed and aligned with REA, so reinstalling it was not necessary.

Useful verification commands:

```bash
npx -y rea-agents@7.2.0 doctor --client codex --provider ghidra --json
codex mcp list
```

Restart Codex after changing its MCP registration. Start it inside the project directory:

```bash
cd ~/Code/reverse
codex
```

The live connectivity test in the next section confirms the final REA and Ghidra integration. The exact terminal output of the registration repair was not retained in this record.

## 10. First successful reverse-engineering experiment

Rather than immediately analyzing a large application like VLC, Codex was asked to verify that native binary analysis actually worked.

Prompt:

> Use the reverse-engineer-anything skill and REA MCP server. Verify that the Ghidra provider is available and that native binary analysis is operational. Report any remaining configuration issues. Do not modify project files.

The agent analyzed a small existing system executable, `/usr/bin/true`, to verify the workflow.

### Verified results (as reported by Codex)

| Check | Result |
| --- | --- |
| Target binary | `/usr/bin/true` |
| Binary format | ELF |
| CPU architecture | x86-64 |
| Ghidra version | 12.2 |
| Java version | 26.0.2 |
| Procedures inventoried | 131 |
| Strings inventoried | 130 |
| Disassembly of `main` | Successfully retrieved |
| Decompiled pseudocode of `main` | Successfully retrieved |
| MCP timeout | 450 seconds |
| Analysis session | Closed after the test |
| Repository working tree | Clean; no project files modified |

The agent reported the following decompilation evidence identifier:

```text
ev_1f7a781ca93883592bfd397e38c186a0b1b944875856e90bbfc818792b93be90
```

This is an identifier from the local REA session, included as a record of the test. The underlying evidence artifact and actual pseudocode were not exported into this repository or independently examined while writing this document.

The test demonstrated that the toolchain could inspect an ELF executable, enumerate discovered procedures and strings, retrieve assembly instructions, and generate higher-level pseudocode. These counts describe the functions and strings discovered by the analysis tool, not necessarily the complete original source program.

### Optional configuration gaps

The agent reported the following non-blocking items:

- Ghidra checkpoint persistence was disabled.
- Hopper's launcher was unavailable.
- IDA and Kuna were not configured.

These are not required for the planned Ghidra-based static analysis. We can consider checkpoint persistence later if larger investigations need it.

## 11. What we learned

- **Static analysis** examines software without needing to run the target program.
- An **ELF** file is an executable or object-file format commonly used on Linux.
- A **disassembler** translates machine-code instructions into assembly.
- A **decompiler** reconstructs higher-level pseudocode from compiled instructions; the result is not guaranteed to match the original source code.
- **MCP** provides a connection between Codex and REA's analysis operations.
- A successful health check is useful, but a real test on a binary provides stronger evidence that the integration works.
- An investigation should distinguish observations, inferred behavior, and unverified assumptions.

This was a connectivity and native-analysis test, not a full reverse engineering of `/usr/bin/true` or VLC.

## 12. Next steps

- [x] Initialize and push the GitHub repository.
- [x] Upgrade Node.js and configure a supported JDK.
- [x] Install REA and its investigation skill.
- [x] Install and configure Ghidra.
- [x] Verify live native analysis through Codex and REA.
- [ ] Locate the installed VLC executable and its compiled libraries/plugins.
- [ ] Inspect the VLC binary format, dependencies, modular architecture and relevant symbols.
- [ ] Investigate selected parts of MP4 playback and one or more player controls.
- [ ] Build a minimal, visually distinct media player using existing media decoding and playback libraries.
- [ ] Test the demo and document which findings came from reverse engineering versus library reuse.
- [ ] Produce an approximately seven-minute Selicodes video about the experience.

We will keep the investigation narrow and avoid trying to reconstruct a complete media engine or implement video codecs from scratch within the five-day project.

## References

- [REA GitHub repository](https://github.com/morluto/rea)
- [REA installation and setup guide](https://rea.tools/get-started/)
- [REA's first investigation guide](https://rea.tools/first-investigation/)
- [Ghidra releases](https://github.com/NationalSecurityAgency/ghidra/releases)
- [fnm — Fast Node Manager](https://github.com/Schniz/fnm)
- [VLC Media Player](https://www.videolan.org/vlc/)

---

**Day 0 conclusion:** The REA–Codex–Ghidra toolchain is installed and has successfully analyzed a native binary. The project is ready to begin the VLC investigation.
