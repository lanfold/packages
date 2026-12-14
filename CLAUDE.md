# Lanfold package repositories (`lanfold/packages`) — Brief สำหรับ Claude Code

> ตอบผู้ใช้เป็นภาษาไทย · โค้ด, comment, commit, เอกสาร เป็นภาษาอังกฤษ
> การ build `.deb` / `.rpm` อยู่ใน core (`../lanfold/packaging/`, ข้อ 12) · repo นี้แค่รับ package ที่ build แล้วมาทำเป็น repository

## หน้าที่ของ repo นี้
apt และ rpm repository ของ Lanfold ที่ `https://pkg.<domain>` ให้ผู้ใช้ `apt install lanfold` / `dnf install lanfold` และรับอัปเดตผ่าน package manager

**ไม่ใช่**ที่ของ: Alpine (ส่ง `APKBUILD` เข้า `aports`), Arch (AUR repo แยก), plugin (`.lfp` อยู่ที่ `catalog`)

## Hosting
- **Cloudflare R2** bucket ต่อ custom domain `pkg.<domain>` (public read) · ไม่มีค่า egress
- repo นี้เก็บ **เครื่องมือ + config + state ที่ต้อง review** (รายการเวอร์ชันที่ publish แล้ว) ไม่เก็บไฟล์ package ใน git
- Layout บน R2:
  ```
  /lanfold.asc                                   # public signing key
  /apt/dists/stable/{Release,InRelease,Release.gpg}
  /apt/dists/stable/main/binary-{amd64,arm64,armhf}/Packages{,.gz,.xz}
  /apt/pool/main/l/lanfold/*.deb
  /rpm/{x86_64,aarch64,armv7hl}/{*.rpm,repodata/}
  ```

## Flow การ publish
1. core ออก release: `.deb` / `.rpm` + build provenance (artifact attestation) จาก workflow ของ `lanfold/lanfold`
2. workflow ใน repo นี้ (dispatch จาก core หรือเปิด PR ระบุ tag) ดาวน์โหลด → **`gh attestation verify --repo lanfold/lanfold`** ทุกไฟล์ → ตรวจ arch/ชื่อ/เวอร์ชันตรงกับ tag
3. job `sign` ใน environment `signing` (required reviewers, เฉพาะ `main`): เซ็น `.rpm` (`rpmsign`) → สร้าง metadata (`apt-ftparchive`, `createrepo_c`) → เซ็น `InRelease`/`Release.gpg` และ `repomd.xml.asc`
4. sync ขึ้น R2 · ไฟล์ package ที่ publish แล้ว **immutable** ห้ามเขียนทับชื่อเดิม (ต้องออกเวอร์ชันใหม่)

## Key & secrets
- GPG signing key: **RSA 4096** เพื่อให้ใช้ได้กับ apt/rpm ทุก distro ใน matrix (Debian 12, Rocky 9 ...) · ถ้าจะใช้ Ed25519 ต้องทดสอบ rpm บน Rocky/Alma 9 ให้ผ่านก่อน
- private key อยู่ใน environment secret `signing` เท่านั้น · fingerprint ของ public key pin ไว้ใน `install.sh` ของ core และเอกสารบนเว็บ (`lanfold.github.io`)
- R2 token: scope เขียนได้เฉพาะ bucket นี้ · อยู่ใน environment secret
- มีแผนหมุน key (ประกาศ key ใหม่ล่วงหน้า, เซ็นคู่ช่วงเปลี่ยน) เขียนใน `docs/key-rotation.md`

## กติกา
- apt `Release` ต้องมี `Valid-Until` (กัน freeze/replay attack) · rebuild metadata เป็นระยะก่อนหมดอายุ
- เก็บเวอร์ชันเก่าไว้ให้ downgrade ได้ · ถอนเวอร์ชันที่มีช่องโหว่ได้แต่ต้องบันทึกเหตุผลใน git
- job ที่เข้าถึง secret ห้ามรันโค้ดจาก PR (ห้าม `pull_request_target` checkout โค้ด PR)
- Actions pin ด้วย commit SHA · `permissions` ขั้นต่ำ · `persist-credentials: false`
- ทดสอบหลัง publish: ติดตั้งจาก `pkg.<domain>` ใน container ของทุก distro ใน matrix ของ core
- **ยังไม่มีโดเมน** (`<domain>` = `lanfold.eu.org` หรือ `lanfold.dev`, ยังไม่ตัดสินใจ ณ 2026-12-14) · ถามผู้ใช้ก่อนตั้งค่า R2 custom domain
