# 設計

動かすのは自作カーネルだが、Linux が動く水準を目指す。

## ISA

ベースは RISC-V で、将来機には自作したい。

### ベース命令セット

RV64I

### 拡張命令

Linux カーネルに必須な M、A、Zicsr、Zifencei と、Rust で書いたプログラムを実行するために必要な C を実装する。

- C は、Rust でアトミック処理を使える `riscv64imac-unknown-none-elf` を target とするために必要
- F、D は実装が重いらしいので、いったん見送る

### 特権アーキテクチャ

- 特権モード: M / S / U
- 仮想記憶: Sv39
- カーネルは S-mode で動き、SBI（OpenSBI か自作）の上に乗る
- ミスアラインアクセスなどは、M-mode ファームウェアでのエミュレーションも可

### ABI

- RISC-V psABI に従う（LP64、浮動小数点なし）
- Rust のターゲット: `riscv64imac-unknown-none-elf`
