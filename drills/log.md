2026-08-14 | crackme | xor-based check, mov/cmp/jne, Windows x64 calling convention (ecx arg)
2026-08-15 | decode-instruction | lea, ModRM, SIB byte, effective address calculation
2026-08-16 | reverse-function | loop construct with imul accumulator, inc/cmp/jl backward branch
2026-08-17 | crackme | nibble-isolation check via shr/and, dual-branch fail path
2026-08-18 | decode-instruction | REX.W prefix, Group 1 opcode with ModRM opcode-extension field, sub rsp prologue
2026-08-19 | reverse-function | conditional move (cmovle) replacing a branch, max(a,b) pattern
2026-08-20 | crackme | xor mask combined with 32-bit rotate (ror), backward-solving via inverse rotate
2026-08-21 | decode-instruction | movzx zero-extension, byte-operand ModRM decode, Windows x64 rcx-arg struct field access
2026-08-22 | reverse-function | array min-finding loop with scaled-index addressing (r8*4), inc/jmp loop, branch-on-false if-compilation
2026-08-23 | crackme | rolling checksum via rol/add accumulator, per-char loop with movzx and null-terminator test
2026-08-24 | decode-instruction | movsxd sign-extension (32->64), REX.W requirement, mod=01 disp8 ModRM addressing
2026-08-25 | reverse-function | bitwise flag test via and/setne, movzx al->eax return zero-extension
2026-08-26 | crackme | bitwise NOT (complement) check, backward-solving via self-inverse not, byte-masked cmp
2026-08-27 | decode-instruction | RIP-relative addressing (mod=00, rm=101 special case), LEA opcode, disp32 little-endian
2026-08-28 | reverse-function | branchless abs() via sar sign-mask, xor complement, sub two's-complement negation
2026-08-29 | crackme | weighted-sum check via shl+add fold loop (base-2 Horner accumulator), forward-computing target constant from ASCII input
2026-08-30 | decode-instruction | SIB byte no-base special case (mod=00, base=101), scaled index addressing with bare disp32
2026-08-31 | reverse-function | multiply-by-constant via lea scaled-index trick (x*5), Windows x64 ecx-arg, eax return convention
2026-09-01 | reverse-function | pointer-walking loop (add rcx,4) counting nonzero elements, cmp/je skip-accumulate, dec/jnz down-counting loop
2026-09-02 | crackme | sub/neg magnitude check, two's-complement negation flipping x-777 into 777-x, backward-solving via reverse arithmetic
2026-09-03 | decode-instruction | REX.B extending opcode-embedded register field, push/pop always-64-bit default operand size
2026-09-04 | reverse-function | bit-population-count loop via and-mask/shr, test/jnz shift-until-zero termination
2026-09-05 | crackme | multiply-then-mask check via imul/and, modular-inverse backward-solving
2026-09-06 | decode-instruction | Group-1 opcode 0x83 sign-extended imm8, ModRM reg-field opcode extension (/7 = CMP), SIB scale-8 with base+index+disp8
2026-09-07 | reverse-function | signed idiv digit-extraction loop, cdq sign-extension for division, quotient/remainder accumulator pattern
2026-09-08 | crackme | ASCII uppercase-letter bounds check via cmp/jl/jg, offset subtraction to target byte
2026-09-09 | decode-instruction | RSP-as-base SIB detour (ModRM rm=100 escape), SIB base=100/index=100 no-index encoding, mov r/m64 with REX.W
2026-09-10 | reverse-function | in-place array reversal via two-pointer swap, cmp/jge converging loop guard, scaled-index read/write pair
2026-09-11 | crackme | ASCII sum-accumulator check via movzx/add loop, forward-computing target sum from input bytes
2026-09-12 | decode-instruction | REX.X extending SIB index field, no-index sentinel (100) reinterpreted as R12, scale-2 addressing
2026-09-13 | reverse-function | conditional-skip accumulator loop via test/js sign check, pointer increment by 8, dec/jnz countdown
2026-09-14 | crackme | additive accumulator XORed against the loop index each iteration, backward-solving via XOR self-inverse, movzx/test-jz null-terminator loop
2026-09-15 | decode-instruction | JE/JZ short conditional jump (0x74), signed rel8 displacement, backward branch loop pattern
2026-09-16 | reverse-function | pointer-increment scan loop with byte-compare-to-zero termination, pointer-difference length computation (hand-rolled strlen)
2026-09-17 | crackme | positional-weighted accumulator check via imul with index-derived weight, forward-computing target from weighted ASCII sum
2026-09-18 | decode-instruction | CALL rel32 near call opcode 0xE8, RIP-relative displacement computed from next-instruction address, implicit return-address push
2026-09-19 | reverse-function | linked-list node-counting traversal via pointer dereference (mov rcx,[rcx]), null-check test/je loop guard, pointer-chasing struct field access
2026-09-20 | crackme | Caesar-shift cipher check via add/sub with mod-26 alphabet wraparound, backward-solving by inverting the shift and undoing the wrap
2026-09-21 | decode-instruction | REX prefix with no bits set enabling sil/dil/bpl/spl low-byte registers, SETNE opcode 0F 95, ModRM register-direct with ignored reg field
2026-09-22 | reverse-function | stack-frame prologue/epilogue (push/mov/pop rbp) with no locals, movsxd sign-extending scaled-index array read, sum-of-squares accumulator loop
2026-09-23 | crackme | compound length-and-sum check via movzx/add accumulator loop, dual cmp/jne branches, non-unique backward-solving (any byte-sum-500 5-char string)
2026-09-24 | decode-instruction | TEST r/m64,r64 opcode 0x85, REX.W with no extension bits, register-direct ModRM (mod=11) with reg/rm operand roles
2026-09-25 | reverse-function | bsf bit-scan-forward for lowest set bit index, ZF-set-on-zero-source edge case, ffs()-style -1 sentinel fallback
2026-09-26 | crackme | adjacent-byte difference chain requiring uniform characters, branching abs via sub/jns/neg, dual null-terminator lookahead check
2026-09-27 | decode-instruction | JE/JZ near jump opcode 0F 84, rel32 displacement, contrast with short-form 0x74 8-bit displacement limit
2026-09-28 | reverse-function | two-pointer strcmp loop with movzx byte comparison, early mismatch break, byte-difference return convention
2026-09-29 | crackme | LEA as non-memory multiply (x+x*2), shl-by-constant scaling, forward-solving linear equation against hex immediate, sete result
2026-09-30 | decode-instruction | SUB r/m64,imm8 via opcode 83 /5 (group-1 ModRM reg field as opcode extension), Windows x64 shadow space and 0x28 stack allocation for 16-byte alignment
2026-10-01 | reverse-function | cmov conditional moves for branchless clamp, signed cmovl/cmovg condition codes, Windows x64 three-int-arg registers (ecx/edx/r8d)
2026-10-02 | crackme | byte-table lookup via RIP-relative lea and movzx [base+index], unsigned bounds check with ja (negatives rejected), table[i]+i brute-force over small range
2026-10-03 | decode-instruction | XOR r/m32,r32 opcode 0x31 self-xor zero idiom, ModRM C9 same reg both operands, 32-bit write zero-extending to rcx
2026-10-04 | reverse-function | signed divide by power of two via cdq/and/add/sar bias sequence, round-toward-zero vs sar floor rounding, unsigned shr contrast
2026-10-05 | crackme | bswap byte-order reversal combined with xor mask, backward-solving via self-inverse bswap and xor, 32-bit cmp/sete
2026-10-06 | decode-instruction | MOV r/m64,imm32 opcode C7 /0 with REX.W, sign-extended imm32 (mov rax,-1), vs 10-byte imm64 form and 32-bit mov zero-extension
2026-10-07 | reverse-function | Kernighan popcount loop: lea as subtract, x&(x-1) clears lowest set bit, and setting ZF for jne, test/je zero guard
2026-10-08 | crackme | ror rotate-right by 12 combined with add of constant, backward-solving by subtracting then rol (rotate inverse), rotate as bit-wrap not shift
2026-10-09 | decode-instruction | CALL rel32 opcode E8, signed little-endian displacement relative to next instruction, backward call target arithmetic, return-address push
2026-10-10 | reverse-function | unsigned range check via sub-bias + single cmp/setbe (isdigit idiom), unsigned vs signed condition codes, xor-before-cmp to preserve flags
2026-10-11 | crackme | three-operand imul r32,r/m32,imm8, NOT one's complement identity ~y=-y-1, backward-solving multiply against negative-looking hex constant
2026-10-12 | decode-instruction | SHL r/m32,imm8 via opcode C1 /4 ib, ModRM reg-field extension /4 = SHL, shift left as multiply by 2^n
2026-10-13 | reverse-function | neg/sbb carry-flag idiom: neg sets CF if nonzero, sbb eax,eax builds -CF mask, second neg yields branchless x!=0 boolean
2026-10-14 | crackme | bts bit-test-and-set as 1<<n, register bit offset taken mod 32 (multiple valid inputs), xor-zero then cmp power-of-two constant
2026-10-15 | decode-instruction | group-5 opcode FF /0 = INC r/m64 (vs /1 DEC), REX.W, mod=01 disp8 with rbp base (negative -8), in-place memory read-modify-write
2026-10-16 | reverse-function | lea as multiply-add: base+index*scale+disp (3a, 12a+b+7), lea does not touch memory or flags, scale limited to 1/2/4/8
2026-10-17 | crackme | sar arithmetic right shift (sign-fill, floor) vs shr, xor mask then cmp -3, backward-solving to a range of valid inputs, C1 /7 = SAR
2026-10-18 | decode-instruction | 0F two-byte escape, MOVZX r32,r/m8 (0F B6) byte load zero-extended, ModRM+SIB [rcx+rdx], no REX needed for 64-bit addressing
2026-10-19 | reverse-function | struct field access via [rcx+offset], word ptr + movzx for unsigned short fields, imul then add with memory operand, unread field/padding offsets
2026-10-20 | crackme | movsxd sign-extension ecx->rax (48 63), 64-bit add cannot wrap at 32 bits, shr rax,32 extracting the high half as a sign test, cmp eax,-1 (83 F8 FF)
2026-10-21 | decode-instruction | GS segment-override prefix 65, mov rax,gs:[0x60] reads PEB from TEB, SIB with no base/no index = absolute disp32 in 64-bit mode
2026-10-22 | reverse-function | signed divide by power of two: cdq sign mask, and edx,7 bias, add then sar (round toward zero vs sar's floor), no idiv
2026-10-23 | crackme | unsigned div r32: xor edx,edx setup, quotient in eax / remainder in edx, backward-solving dividend = q*d + r
2026-10-24 | decode-instruction | 0F 8C JL rel32 near conditional jump, two-byte 0F 8x vs short 7x rel8, signed displacement relative to next instruction, SF!=OF
2026-10-25 | reverse-function | rep stosd fill: implicit rdi/eax/ecx operands, rdi callee-saved on Windows x64 (push/pop), direction flag clear, count 0 is a no-op
2026-10-26 | crackme | bswap byte-order reversal (endianness swap, self-inverse), xor 0xFF mask then cmp, backward-solving by xor then re-bswap
2026-10-27 | decode-instruction | 0F 1F /0 multi-byte NOP (nop dword ptr [rax+rax*1+0]), ModRM+SIB+disp8 sized padding, function alignment, 66 90 / 0F 1F 00 / 0F 1F 40 00 variants
2026-10-28 | reverse-function | unsigned range-check trick: lea eax,[rcx-48] subtract, cmp 9 + setbe (unsigned CF/ZF) folds two bounds into one compare, isdigit
2026-10-29 | crackme | ror rotate right (C1 /1, no bits lost vs shr), xor mask then cmp, backward-solving by xor then rol
2026-10-30 | decode-instruction | E8 rel32 near CALL, little-endian negative displacement relative to next instruction, return address push (rsp-=8) and ret, Windows x64 shadow space
2026-10-31 | reverse-function | variable shift count must be in cl (mov ecx,edx), shr logical zero-fill, and 1 masks bit n, shift count masked to 5 bits (n&31)
2026-11-01 | reverse-function | bt bit-test into CF (no modify), setc al + movzx to widen flag to 0/1, register bit index taken mod 32
2026-11-02 | crackme | lea scale-by-5 [rcx+rcx*4] (no flags), neg two's complement negate, add then cmp with negative immediate, backward-solving by dividing by -5
2026-11-03 | decode-instruction | 0F 4x CMOVcc conditional move (cmovg = 0F 4F), condition nibble, ModRM reg=dest rm=src, branchless signed max, no flags modified
2026-11-04 | reverse-function | bsr bit-scan-reverse (0F BD) highest set bit index = floor(log2), zero-source undefined dest/ZF set, or ecx,1 guard, 31-clz equivalence
2026-11-05 | crackme | imul r32,r/m32,imm (6B /r) three-operand multiply keeps source intact, add then cmp, backward-solving by dividing (odd multiplier invertible mod 2^32)
2026-11-06 | decode-instruction | MOV r/m8,imm8 opcode C6 /0 ib, disp8 then imm8 operand order, byte-sized store, ModRM reg field as /0 extension
2026-11-07 | reverse-function | one-operand mul r/m32 (F7 /4) unsigned edx:eax 64-bit product, implicit eax input, high half via mov eax,edx, CF/OF set when edx nonzero
2026-11-08 | crackme | movsx r32,r/m8 (0F BE) sign-extension of cl, upper ecx bits ignored, add then cmp, backward-solving to negative byte 0xFB vs movzx
2026-11-09 | decode-instruction | FF /2 indirect near CALL r/m64, call qword ptr [rip+disp32] via IAT slot, mod=00 rm=101 RIP-relative, pointer address = next instruction + disp, contrast with E8 direct
2026-11-10 | reverse-function | cdq sign-extend eax into edx (sign mask 0/-1), xor then sub trick = branchless abs, two's-complement negate via ~x+1, INT_MIN edge case
2026-11-11 | crackme | two-argument check (ecx + edx second arg), lea [rcx+rdx] non-destructive register add, sub difference, two jne fail paths, xor eax,eax zero return, solving simultaneous equations
2026-11-12 | decode-instruction | TEST r/m8,imm8 opcode F6 /0 ib (group F6 /2 NOT /3 NEG), mod=01 disp8 then imm8, AND-without-store flag check of a struct bit field, ZF=1 when bit clear
2026-11-13 | reverse-function | while-loop layout (jmp to bottom condition, cmp/jne back-edge), dec/inc, x & (x-1) clears lowest set bit, Kernighan popcount
2026-11-14 | crackme | xor reg,imm self-inverse, rol rotate-left wraparound (bits re-enter at bottom) vs shl, undoing rol with ror, backward-solving
2026-11-15 | decode-instruction | 66 operand-size override prefix (32->16 bit), MOV r/m16,r16 opcode 89 /r store direction vs 8B load, mod=01 disp8, word store to struct field vs dword overwrite
2026-11-16 | reverse-function | align-up idiom (x+15) & ~15, and with negative imm -16 as a low-bit clearing mask, add-then-mask turns round-down into round-up
2026-11-17 | crackme | movzx r32,r/m16 (0F B7) low-word zero-extension, shr 16 extracts high word, splitting a dword into two 16-bit halves, two-condition check, recombining halves
2026-11-18 | decode-instruction | two-operand IMUL r64,r/m64 (0F AF /r), REX.W, register-direct ModRM with reg as destination, low-64-bit truncated product vs one-operand mul writing rdx:rax
2026-11-19 | reverse-function | add sets CF on unsigned wraparound (vs OF for signed), mov preserves flags, cmovnc conditional move on carry, branchless saturating unsigned add clamping at UINT_MAX
2026-11-20 | crackme | little-endian word load (movzx r32, word ptr [rcx]) reading two string chars as one number, xor 0x20 ASCII case flip, null-terminator length check at [rcx+2]
2026-11-21 | decode-instruction | shift-by-one form D1 /7 SAR r/m32 (no imm8, vs C1 ib), ModRM reg=111 extension, arithmetic vs logical (D1 /5 SHR) shift, sign-fill rounds toward -inf vs C signed division toward zero
2026-11-22 | reverse-function | division by constant via magic-number multiply (0xAAAAAAAB = ceil(2^33/3)), one-operand mul high half in edx as >>32, extra shr, recovering divisor as 2^(32+s)/magic
2026-11-23 | crackme | shr-by-1 then xor with original (Gray code x ^ (x>>1)), self-referential mixing, bit-by-bit top-down solving where each bit = result bit ^ x bit above, shr zero-fill top bit passes through
2026-11-24 | decode-instruction | BT r/m32,imm8 via 0F BA /4 ib (group /5 BTS /6 BTR /7 BTC), register-direct ModRM, bit copied into CF not ZF, jc/jnc branch on single flag bit
2026-11-25 | reverse-function | setg/setl signed setcc pair reading one test's flags, xor-zero before test (setcc writes only a byte, xor clobbers flags), subtracting two booleans for branchless sign() -1/0/1, qsort comparator idiom
2026-11-26 | crackme | imul reg,reg squaring (x*x, non-invertible so no backward-solving), quadratic x*(x+1) solved by estimating near the square root, unsigned ja upper-bound guard excluding the wrapped negative root -11
2026-11-27 | decode-instruction | Group-1 opcode 81 /4 id AND r/m32,imm32 full 4-byte immediate vs 83 sign-extended imm8 range -128..127, little-endian imm32, & 0xFFF page-offset mask
2026-11-28 | reverse-function | shr shifts the dropped bit into CF, adc reg,0 adds the carry back, (x>>1)+(x&1) round-half-up halving, overflow-free (x+1)/2 at UINT_MAX
2026-11-29 | crackme | dec/jnz countdown loop with ecx as loop counter, repeated add as multiplication (eax = 7*x), test/jz zero guard against dec wrapping 0 to 0FFFFFFFFh (2^32 iterations)
2026-11-30 | decode-instruction | XCHG r/m32,r32 opcode 87 /r, mod=00 [rdx] no-disp ModRM, operand swap returning old value, implicit LOCK with memory operand (no F0 needed), spinlock acquire / InterlockedExchange
2026-12-01 | reverse-function | x & -x isolate lowest set bit, neg as ~x+1 flipping bits above the lowest 1, mov/neg/and on the same value, contrast with x & (x-1), BMI1 blsi
2026-12-02 | crackme | popcnt population count (F3 0F B8 /r), counting 1 bits as a constraint, shr 4 discarding the low nibble, combining popcnt with a high-bits match to force unknown low bits to zero
2026-12-03 | decode-instruction | Group-3 opcode F7 /7 IDIV r/m64 (vs /6 DIV), REX.W, register-direct ModRM F9, 128-bit rdx:rax dividend, cqo (48 99) sign-extension setup vs xor edx,edx for unsigned, quotient in rax / remainder in rdx, truncation toward zero, #DE on /0 or INT64_MIN/-1
2026-12-04 | reverse-function | overflow-free unsigned average (a&b)+((a^b)>>1), a+b = (a^b) + 2*(a&b) xor-as-sum-without-carry / and-as-carry decomposition, two-arg ecx/edx, naive (a+b)/2 wraparound at 2^32
2026-12-05 | crackme | bsf bit-scan-forward (0F BC) lowest set bit index, ZF set and undefined dest on zero source with jz guard, bsf == bsr meaning exactly one set bit (power-of-two test)
2026-12-06 | decode-instruction | BSWAP r32 opcode 0F C8+rd register-in-opcode (no ModRM), byte-order reversal big-endian to little-endian, ntohl/_byteswap_ulong, REX.W 64-bit swap, rol r16,8 for 16-bit
2026-12-07 | reverse-function | tail call via jmp instead of call (callee's ret returns to our caller), loading ecx/edx args before the jump, js sign-flag early return, no prologue/shadow space needed
2026-12-08 | crackme | parity flag PF (even count of 1 bits in the result's low byte only), jpo/jpe (7B/7A) branching on PF, test cl,1 odd check, shr 4 high-nibble match, multiple valid inputs (smallest A3h), ucomiss NaN sets PF
2026-12-09 | decode-instruction | LOCK prefix F0 with XADD r/m32,r32 (0F C1 /r), mod=00 [rcx] ModRM 01, exchange-then-add fetch-and-add returning old value, XADD not implicitly locked unlike XCHG, InterlockedExchangeAdd / refcount increment
2026-12-10 | reverse-function | switch compiled to a jump table, single unsigned cmp/ja bounds check, table of 4-byte image-relative offsets (lea rip-relative + movsxd + add), indirect jmp rax, grouped cases sharing one target, mov eax,ecx zero-extending the index
2026-12-11 | crackme | legacy high-byte register ch (bits 8-15 of ecx) vs cl, 8-bit sub on byte registers wrapping at 256, cmp ecx,0FFFFh 16-bit range guard, assembling x from high/low bytes, little-endian byte order as string "KM", ah/bh/ch/dh not encodable with REX prefix
2026-12-12 | decode-instruction | REX.R extending ModRM reg field (4C = W+R), 8B /r mov r10,rcx register-direct D1, ntdll syscall stub: syscall clobbers rcx/r11 so arg 1 moves to r10, mov eax,<ssn> then syscall
2026-12-13 | reverse-function | fifth integer argument passed on the stack at [rsp+28h] (8-byte return address + 32-byte shadow space), only rcx/rdx/r8/r9 in registers, r8d/r9d 32-bit sub-registers, offset shifts after push/sub rsp, imul with stack memory operand
2026-12-14 | crackme | repe cmpsb string compare (inline memcmp), implicit rsi/rdi/ecx operands, ZF after repe meaning all bytes matched, counted null terminator forcing exact length, hex key bytes decoded as ASCII, rsi/rdi callee-saved
2026-12-15 | decode-instruction | SSE MOVAPS store 0F 29 /r (vs 0F 28 load, 66 0F 29 MOVAPD, 0F 11 MOVUPS), ModRM reg field naming xmm6, rsp SIB base with disp8, xmm6-xmm15 callee-saved on Windows x64, 16-byte alignment #GP fault
2026-12-16 | reverse-function | struct returned by value via hidden pointer in rcx (only 1/2/4/8-byte structs come back in rax), visible args shifted to rdx/r8, writes through [rcx+offset], callee returns the buffer address in rax
2026-12-17 | crackme | sar arithmetic right shift (sign-fill vs shr zero-fill), backward-solving high bits from a negative sar result plus and-0Fh low-nibble pin (unique x=-43), sar floors toward -inf vs C signed / truncating toward zero
2026-12-18 | decode-instruction | MOVSX r32,r/m8 (0F BE /r) sign-extending byte load vs MOVZX 0F B6, bit 7 copied into upper bits (9Ch -> -100 vs 156), mod=01 [rdx+8] disp8, second arg in rdx, MSVC plain char signed
2026-12-19 | reverse-function | non-leaf function calling another: value kept across call in callee-saved rbx (push/pop) because rdx is volatile, sub rsp,20h shadow space before call, push+20h restoring 16-byte rsp alignment at the call, ecx arg passed through untouched
2026-12-20 | crackme | jo jump-on-overflow (opcode 70) after add eax,eax, OF signed overflow vs CF unsigned carry, two wraparound preimages of 2x = 0FFFFFFF6h (-5 and 7FFFFFFBh), jo rejecting the aliased one, jc picking the opposite input
2026-12-21 | decode-instruction | mandatory prefix F3 changing the opcode (not REP), TZCNT r32,r/m32 (F3 0F BC /r) vs BSF 0F BC, register-direct ModRM C1, trailing-zero count (28h -> 3), zero input: TZCNT 32 + CF vs BSF ZF + undefined dest, F3 ignored on pre-BMI1 CPUs
2026-12-22 | reverse-function | scalar double SSE math (cvtsi2sd, mulsd, addsd), position-based int/float argument slots (ecx then xmm1, xmm2), xorps clearing xmm0 to break false dependency, floating-point return in xmm0
2026-12-23 | crackme | 8-byte string compare via one qword load (mov rax,[rcx]), little-endian ASCII in a 64-bit constant, per-byte xor key 01h, mov reg,imm64 needed because cmp only takes a sign-extended imm32, null check at [rcx+8]
2026-12-24 | decode-instruction | CMPXCHG r/m32,r32 (0F B1 /r) with LOCK prefix F0, implicit eax comparand, ZF=1 store on match vs eax loaded with old value on mismatch, compare-and-swap / InterlockedCompareExchange, mod=00 [rcx] ModRM 11
2026-12-25 | reverse-function | C++ virtual call through a vtable: mov rax,[rcx] loads table pointer, call qword ptr [rax+10h] = slot 2, rcx passed through as hidden this, 28h = shadow space + alignment, constructor stores vtable address
2026-12-26 | crackme | SSE2 packed byte compare: movdqu 16-byte load, pcmpeqb FFh/00h per byte, pmovmskb top bits into eax, and 3Fh / cmp 1Fh requiring bytes 0-4 equal and byte 5 different (full key fails), SIMD strlen/memcmp idiom
2026-12-27 | decode-instruction | SHRD r/m32,r32,imm8 (0F AC /r ib) double-precision shift right, vacated top bits filled from reg operand's low bits, register-direct ModRM D0, edx:eax as one 64-bit value, 64-bit shift on 32-bit code / __shiftright128
2026-12-28 | reverse-function | 2D array indexing grid[row][col], row-major flat layout, row stride 48 via lea x3 + shl 4, recovering column count = stride / element size, single load vs int** double load, row count not recoverable
2026-12-29 | crackme | chained XOR check where al carries over between loop passes (each table byte is the key for the next char), backward-solving as table[i-1]^table[i], CBC-style chaining, missing null-terminator check accepts longer inputs
2026-12-30 | decode-instruction | INT imm8 (CD ib) no ModRM, int 29h = __fastfail, reason code in ecx (2 = stack cookie failure, 3 = corrupt list, 7 = fatal app exit), kernel terminates without exception handlers, exception code C0000409h
2026-12-31 | reverse-function | FNV-1a string hash loop, recognising algorithms by magic constants (811C9DC5h offset basis, 1000193h prime), xor-then-multiply (FNV-1a) vs multiply-then-xor (FNV-1), low-32-bit truncation, API-name hashing in malware
2027-01-01 | reverse-function | recursion (function calling itself) summing a binary tree, null-pointer base case, node layout value/+8 left/+10h right, two self-calls = tree vs one pointer = list, callee-saved rbx/rsi preserved per level on the stack
2027-01-02 | crackme | atoi decimal-parse loop (eax*10 + c - 30h) via two chained lea (x5, then x2 plus digit), converting a hex constant to decimal text, missing digit validation accepts non-digit input (3132A) and leading zeros
