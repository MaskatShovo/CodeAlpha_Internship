# CodeAlpha cybersecurity internship

Target: complete four focused projects by December 10, 2026, working about three hours daily.
Official deadline supplied by the user: December 31, 2026. Dates use Asia/Dhaka.

## Delivery sequence

| Date | Work | Acceptance evidence |
| --- | --- | --- |
| Dec 1 | Set up repositories and verify tooling | Independent local repositories, environment report, first sniffer demo |
| Dec 2-3 | Basic Network Sniffer | Live capture, offline replay, IP/protocol/payload display, failure handling, README and demo |
| Dec 4-5 | Network Intrusion Detection System | Snort or Suricata installed, custom rules, controlled traffic, observed alerts and documented response |
| Dec 6-7 | Secure Coding Review | Named application and revision, manual/static review, verified findings, remediation and retest evidence |
| Dec 8 | Phishing Awareness Training | Recognition examples, fake websites, social engineering, reporting, quiz and answer explanations |
| Dec 9 | Integration and handover checks | Fresh-clone setup for each repository, final docs and screenshots |
| Dec 10 | Demonstrations and submission preparation | Videos and verified repository links; submit when the official form is available |

## Repository boundaries

- `CodeAlpha_NetworkSniffer`: Python command-line packet capture and analysis.
- `CodeAlpha_PhishingAwareness`: training material and quizzes.
- `CodeAlpha_SecureCodingReview`: scoped review, findings, remediation and verification evidence.
- `CodeAlpha_NetworkIDS`: IDS configuration, rules, traffic generator and alert/response evidence.

These are independent repositories, not forks. They are published as private repositories owned by `MaskatShovo`, with repository-local commit identities using the owner's GitHub noreply address. The workspace repository links the four projects as Git submodules. Do not rewrite existing authorship. Each repository must retain required third-party attribution.

## Scope controls

Use a CLI for the sniffer, an isolated IDS lab, a small application for review, and slides plus quizzes for training. Optional dashboards are deferred. Every project needs reproducible instructions, real validation evidence, limitations and a short demonstration. Generated sample packets are labelled synthetic and never count as proof of live capture.

## Environment observations (December 1)

- Windows, Python 3.13.0, Git 2.41.0 available.
- Shared local Python environment: `.venv` (not a submission artifact).
- Npcap service/library not detected: live Windows capture still needs driver setup.
- WSL reports not installed; Docker, Snort and Suricata commands not detected.
- Offline PCAP analysis can be developed and verified without a capture driver.

Updated setup: Npcap 1.90 is installed and running. Native Suricata 8.0.8 was extracted from its signed official MSI; configuration and offline detection pass. Direct live PCAP startup crashes on this Windows build, so the verified live lab uses Scapy capture and closed PCAP batches fed continuously into Suricata. Two live markers produced two alerts; two benign live messages produced zero. WSL/Docker are unnecessary. Sniffer and IDS have 6 and 4 passing tests respectively, plus clean-environment checks. Screenshots, recordings and final delivery review remain.

## Completion checklist per repository

- [ ] Core brief behavior implemented
- [ ] Normal and failure cases verified
- [ ] README setup reproduced from a fresh checkout
- [ ] Evidence and limitations recorded accurately
- [ ] No secrets, personal traffic or unrelated account metadata in tracked files
- [ ] Submission owner configures Git identity and remote
- [ ] Demo recorded and submission links checked
