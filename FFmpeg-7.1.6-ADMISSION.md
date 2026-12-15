# FFmpeg 7.1.6 — Final Admission

Standard: DEVSTD-LOCAL-20261215-08
CatalogID: ASM-006; V10
Scope: EONVIUM_COMMON
Projects: ALL
License: LGPL-2.1-or-later
Language: C and existing upstream Assembly
Target: Linux x86-64 SysV; Intel Core i5-3470
SourceCommit: e63af550b4fdf86a9afe370177adaae10f5a5cbf
SourceSHA256: d1406dea139dba8b99409d78222272fe25fe30cc5dad7e11c70874f45e4ed17f

## Configuration

--arch=x86_64
--cpu=ivybridge
--enable-shared
--disable-static
--disable-autodetect
--disable-gpl
--disable-nonfree
--disable-version3
--disable-programs
--disable-doc
--disable-network
--disable-hwaccels
--disable-v4l2-m2m
--disable-avdevice
--disable-postproc
--enable-zlib
--enable-pthreads
--enable-runtime-cpudetect
--x86asmexe=nasm

## Dependency closure

- Approved zlib 1.3.1
- libc, libm, pthreads
- Owner compiler, linker and make
- NASM 2.16.01-1build1: build-time only
- No unauthorized external dependencies
- No GPU acceleration
- libass requires independent admission

## Mandatory integration conditions

Use stable public C APIs.
Respect context, frame, packet and buffer ownership.
Validate dimensions, capacities, strides and sample formats.
Handle EAGAIN, EOF, errors, draining and flushing.
Respect timestamp and time-base contracts.
Serialize application access to mutable contexts.
Do not force unsupported CPU instruction sets.
Preserve upstream licenses and copyright notices.
Preserve approved versions without automatic upgrades.

## Disposition

StaticReview: PASS
OwnerApproval: OWNER_APPROVED
ApprovalDate: 2026-12-15
DeveloperEvaluation: NOT_RUN_OWNER_POLICY
OwnerEvaluation: NOT_REPORTED
