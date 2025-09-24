# Reflection on AI Use (Development & Lessons Learned)

## How AI Was Used
- Cross-checked modern crypto recommendations (AES-256-GCM, SHA-256, DH14+, TLS 1.2/1.3).
- Drafted and iterated the README for clear **business value** messaging and rubric alignment.
- Produced annotated starter configs for OpenVPN and IKEv2/IPsec, then simplified for clarity.
- Converted narrative content into checklist-style Markdown with acceptance criteria.

## What Worked Well
- **Speed**: AI accelerated first-draft creation of complex security documentation.
- **Coverage**: Helped ensure all major domains (auth, crypto, logging, segmentation, HA, posture).
- **Polish**: Improved portfolio readability and professional tone for GitHub.

## What Needed Human Judgment
- Removing deprecated/weak protocols (PPTP, L2TP without IPsec, 3DES/RC4, MD5/SHA1).
- Choosing defaults that balance security with compatibility (e.g., GCM vs CBC, lifetimes).
- Making the checklist concise and operational (avoid vendor-specific noise).

## Lessons Learned
- AI is excellent for drafting and organizing, but **security accuracy requires validation**.
- Checklists with **acceptance checks** make adoption in real teams much easier.
- Documentation quality (README, structure, license) materially affects employability.

