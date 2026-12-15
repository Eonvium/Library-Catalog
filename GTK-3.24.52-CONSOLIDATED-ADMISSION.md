# GTK 3.24.52 — consolidated common library static admission

Standard: DEVSTD-LOCAL-20261215-08. Scope: EONVIUM_COMMON. Date: 2026-12-15. Target: Linux Mint x86-64 SysV, Intel Core i5-3470 (Ivy Bridge). Static disposition: ADMISSION_READY; Owner-approved 2026-12-15 for the bounded profile below. Publication is completed by Owner Local PC CLI; exact mirror revisions are recorded in the associated catalog rows. No runtime claims; DeveloperEvaluation=NOT_RUN_OWNER_POLICY; OwnerEvaluation=NOT_REPORTED.

Inputs: Owner-uploaded EONVIUM-GTK-STATIC-ADMISSION.tar.gz (34 original source-review packages), libxml2-2.14.5-source-review.tar.gz, existing EONVIUM-ADMISSION-EVIDENCE-REV08.txt acquisition records and EONVIUM-LOCAL-VERIFICATION.txt. Reused prior package SHA-256 values (not recomputed). Original archive SHA-256 or git commit separately identified. Existing nine approvals unchanged; zlib 1.3.1 reused. No source changes or new acquisition. Original sources and all notices retained. Source location before publication: $HOME/EONVIUM/Libraries/Incoming/REV-01.TLQoX7uZ/<PackagePath>. No mirror commit claimed before Owner publication.

## Selected configuration and dependency boundary

- Shared native libraries, X11 desktop path; original GTK OpenGL/GLSL and graphics capabilities preserved, including GLX, existing platform EGL/GL interfaces where applicable. No general GPU prohibition. No new EONVIUM shader or GPU algorithm. Existing OS display server, XKB session/locale/cursor facilities, GL/GLX/EGL provider and public SDK headers, libc (including iconv/intl), libm, pthread, dl, sockets, and local D-Bus session facility are documented target platform interfaces under DevStd README §3. No admission of an arbitrary new graphics driver or binary. Preserve platform feature detection and explicit context errors. No claim of actual installed driver compatibility or successful runtime.
- Common C ABI; HarfBuzz original C++ internal implementation selected for shaping with existing C ABI. Native C/C++ toolchain and required compiler runtime only; no new adapter. libffi original assembly selected for SysV ABI. Build baseline `-march=x86-64 -mtune=ivybridge`; no global AVX2/FMA/AVX512 flags. pixman x86 MMX/SSE2/SSSE3 dispatch (Meson options and pixman-x86.c); libjpeg-turbo upstream x86 NASM SIMD detection (jsimd.c and jsimdcpu.asm CPUID/XGETBV); no forced ISA. Ordinary Owner toolchain (GCC/G++, NASM, assembler/linker, Meson/Ninja, CMake, Autotools, make, pkg-config, upstream Python 3, gettext, gperf, bison, applicable bundled generators and shell utilities); authorized solely on Owner PC for existing upstream builds. No new executable helper, runtime Python or downloads. Use original release configure where supplied. Keep pinned dependencies visible in pkg-config/CMake search path; prevent optional accidental host library resolution and Meson network fallback (local bundled GVDB remains available). Use only selected outputs; no install/run of tests, benchmarks or demos by Developer.
- GLib: PCRE2 8-bit, libffi, zlib and local `subprojects/gvdb` (included COPYING and sources). Disable optional mount/SELinux/sysprof/libelf/introspection and tests; use libc iconv/intl. PCRE2: shared 8-bit, UTF/Unicode enabled, JIT off, tools/tests off; no sljit execution dependency. libffi: SysV native C/assembly. Expat: shared parser, no optional test/tools. libxml2: CMake shared, parser/reader/writer/XPath enabled; HTTP/ICU/LZMA/Python/modules/programs/tests off; libc iconv, threads; no application external entity retrieval. libpng uses pinned zlib. libjpeg-turbo existing dispatch and shared JPEG/TurboJPEG API; Java disabled. No additional codec acquisition.
- FreeType: zlib and PNG enabled; optional HarfBuzz disabled on FreeType side to avoid cycle; unselected Brotli/bzip2 disabled. Fontconfig: Expat backend, explicit shared admitted fonts, no fontations; json-c is test-only in inspected Meson files; use pinned font configuration, preserve cache behavior via Owner tools. FriBidi: bundled Unicode tables/generators. HarfBuzz: FreeType and GLib enabled; no ICU/Graphite/Fontations/Harfrust/KBTS/WASM, Cairo optional disabled to avoid cycle; existing C ABI. Cairo: Xlib/XCB, FreeType, Fontconfig, GLib/GObject, PNG, zlib enabled; optional LZO/GTK2 utils/spectre unselected. Pango: Cairo, FreeType, Fontconfig enabled; optional Xft/libthai disabled for this profile. GDK-Pixbuf PNG/JPEG (bundled loaders); GIF is bundled and may remain enabled, TIFF unselected, GIO MIME sniffing off (native loaders retain their own recognition). This avoids requiring shared-mime-info for the selected profile.
- X11 release sources: xorgproto headers, xtrans C transport include, xcb-proto XML and bundled xcbgen are build inputs; 32 runtime library source packages plus 3 protocol/build packages. XCB generates native interfaces with upstream generator; Xdmcp uses libc arc4random_buf/getentropy on target glibc, no libbsd needed. AT-SPI2 Core includes ATK and bridge in the same package; X11 enabled, gtk2 adaptor and systemd integration not required; uses pinned D-Bus and libxml2. D-Bus uses Expat, no additional SELinux/AppArmor/systemd link dependency selected; local session service retained. libepoxy GLX and EGL dispatch retained with OS provider; libxkbcommon is an included common auxiliary library, not strictly mandatory in GTK X11; its X11 API uses pinned xcb/xcb-xkb, optional registry not needed. XKB names-based lookup uses platform keymap configuration, not new EONVIUM resource admission.
- GTK: `x11_backend=true`, `wayland_backend=false`, `broadway_backend=false`, `xinerama=yes`, `introspection=false`, `demos=false`, `examples=false`, `tests=false`, `cloudproviders=false`, `tracker3=false`, `profiler=false`, `print_backends=file,lpr`, `colord=no`. Keep source intact. Xdamage/Xcomposite are optional in GTK Meson and not selected as new source dependencies; do not accidentally resolve unadmitted copies. Wayland, CUPS/colord, other OS backends and optional future features are not part of this closure, not prohibited for other products. No `GDK_GL=disable` requirement. GTK use is not limited to ET/LLS. All product-specific capability and dependency records remain necessary.
- Shared LGPL libraries: retain exact license texts, notices, upstream corresponding sources and applicable relinking/redistribution obligations. D-Bus GPL-only standalone tools and build/test utilities not treated as permissive library API; retain all file-specific terms. Cairo LGPL option; FreeType FTL option. No source removal or changes. Preserve source-level third-party notices and generated table licenses.

## Per-package source and public API evidence

Package SHA-256 values are from existing acquisition register, upstream identifiers checked against each included PROVENANCE.txt. Source paths below are relative to original source root (inner archive root for release tarballs). License files and selected public API implementation/declaration paths read; this is a scoped integration review, not a security audit. API list describes reviewed usage, not a replacement ABI.

### libffi 3.4.6 — Core
- Upstream: https://github.com/libffi/libffi.git
- Immutable identity: `3d0ce1e6fcf19f853894862abcbac0ae78a7be60`
- Existing package SHA-256: `56c4c5b51a0a13b3509c6284463b95016f56876fd76d9f730056cb5ac7dc9d70`
- Package: `Library-Core/libffi-3.4.6-source-review.tar.gz`
- License: MIT. Source notices: `LICENSE; LICENSE-BUILDTOOLS`.
- Dependencies: libc; x86-64 SysV.
- Public interface: `ffi_prep_cif; ffi_call`.
- Contract: Check FFI_OK; keep CIF, type and argument storage live and correctly aligned; exact signature and return storage; no foreign ABI assumptions.
- Source evidence read: `include/ffi.h.in; src/x86/ffi64.c; src/x86/unix64.S`.

### PCRE2 10.45 — Core
- Upstream: https://github.com/PCRE2Project/pcre2.git
- Immutable identity: `2dce7761b1831fd3f82a9c2bd5476259d945da4d`
- Existing package SHA-256: `bd89bdcf53678836f47f807e544b2394ef3403bf69dcad668de7e82701e3f85e`
- Package: `Library-Core/PCRE2-10.45-source-review.tar.gz`
- License: BSD-3-Clause. Source notices: `COPYING; LICENCE.md`.
- Dependencies: libc.
- Public interface: `pcre2_compile_8; pcre2_match_8; pcre2_match_data_free_8; pcre2_code_free_8`.
- Contract: 8-bit explicit byte lengths; check compile/match errors; bounded match/depth/heap limits; separate mutable match data; no JIT.
- Source evidence read: `src/pcre2.h.in; src/pcre2_compile.c; src/pcre2_match.c`.

### glib 2.80.5 — Platform
- Upstream: https://download.gnome.org/sources/glib/2.80/glib-2.80.5.tar.xz
- Immutable identity: `9f23a9de803c695bbfde7e37d6626b18b9a83869689dd79019bf3ae66c3e6771`
- Existing package SHA-256: `220880634f6f788968cd2787e5bf807af627d4925fde019daaf9f83a1e390259`
- Package: `Library-Platform/glib-2.80.5-source-review.tar.gz`
- License: LGPL-2.1-or-later. Source notices: `COPYING; LICENSES/LGPL-2.1-or-later.txt`.
- Dependencies: libffi; PCRE2; zlib 1.3.1 (approved); bundled GVDB; libc/pthread/dl.
- Public interface: `g_malloc; g_free; g_object_ref; g_object_unref; g_main_context_iteration; g_file_new_for_path`.
- Contract: Match GLib allocator/free; fatal OOM for g_malloc, nullable g_try_malloc; honor transfer/floating references and GError ownership; serialize mutable objects; main-context ownership.
- Source evidence read: `glib/gmem.c; gobject/gobject.c; gobject/gclosure.c; glib/gmain.c; gio/gfile.h; subprojects/gvdb/meson.build`.

### Expat 2.7.1 — Formats
- Upstream: https://github.com/libexpat/libexpat.git
- Immutable identity: `f9a3eeb3e09fbea04b1c451ffc422ab2f1e45744`
- Existing package SHA-256: `f184e57b6a4c26b0a0c32e28830ed15f6d1fc664b9476059f1a3dabbc52ed4fd`
- Package: `Library-Formats/Expat-2.7.1-source-review.tar.gz`
- License: MIT. Source notices: `COPYING`.
- Dependencies: libc.
- Public interface: `XML_ParserCreate; XML_Parse; XML_ParserFree`.
- Contract: Length is int; check status/error code, cap input and expansion; callbacks live for parser lifetime; no application external entity fetching.
- Source evidence read: `expat/lib/expat.h; expat/lib/xmlparse.c`.

### libxml2 2.14.5 — Formats
- Upstream: https://github.com/GNOME/libxml2.git
- Immutable identity: `74f3154320df8950eceae4951975cc9dfc3a254d`
- Existing package SHA-256: `4330595543bfc3a4533c783b3c373c31be4660794a0c3fae58d48512ac65aca5`
- Package: `Library-Formats/libxml2-2.14.5-source-review.tar.gz`
- License: MIT; individual notices retained. Source notices: `Copyright`.
- Dependencies: libc; pthread; libc iconv.
- Public interface: `xmlReadMemory; xmlReaderForMemory; xmlFreeDoc; xmlFreeTextReader; xmlNewTextWriterMemory`.
- Contract: Bound int lengths and resources; NULL/error handling; xmlFree for library allocations; no implicit external entity or network retrieval; independent mutable parser contexts.
- Source evidence read: `include/libxml/parser.h; include/libxml/xmlreader.h; include/libxml/xmlwriter.h; parser.c; xmlreader.c; xmlwriter.c; tree.c`.

### libpng 1.6.50 — Formats
- Upstream: https://github.com/pnggroup/libpng.git
- Immutable identity: `2b978915d82377df13fcbb1fb56660195ded868a`
- Existing package SHA-256: `2bb02fb6c0586375398ede7d1ca27ac3873be3bcb6749d9bd4fa5d467d9a7953`
- Package: `Library-Formats/libpng-1.6.50-source-review.tar.gz`
- License: Libpng-2.0; legacy notices. Source notices: `LICENSE`.
- Dependencies: zlib 1.3.1 (approved); libc; libm.
- Public interface: `png_create_read_struct; png_read_info; png_destroy_read_struct; png_image_begin_read_from_memory`.
- Contract: Check allocation and dimensions/rowbytes; handle documented setjmp error path in classic API; use matching destroy; per-image state.
- Source evidence read: `png.h; pngread.c; pngerror.c`.

### libjpeg-turbo 3.1.1 — Formats
- Upstream: https://github.com/libjpeg-turbo/libjpeg-turbo.git
- Immutable identity: `7723f50f3f66b9da74376e6d8badb6162464212c`
- Existing package SHA-256: `369b65ab4e41a98255a4044c1583deabb17031376abe76b90d782725b5995613`
- Package: `Library-Formats/libjpeg-turbo-3.1.1-source-review.tar.gz`
- License: IJG; BSD-3-Clause; Zlib (component-specific). Source notices: `LICENSE.md`.
- Dependencies: libc; NASM build input for upstream SIMD.
- Public interface: `jpeg_read_header; jpeg_start_decompress; jpeg_destroy_decompress; tj3Init; tj3Destroy`.
- Contract: Check dimensions, components and stride; preserve error manager lifetime and longjmp boundary; validate destination capacity; destroy handle. Separate per-image state.
- Source evidence read: `src/jpeglib.h; src/turbojpeg.h; src/jdapimin.c; src/jdapistd.c; simd/x86_64/jsimd.c; simd/x86_64/jsimdcpu.asm`.

### FreeType 2.13.3 — Graphics
- Upstream: https://download.savannah.gnu.org/releases/freetype/freetype-2.13.3.tar.xz
- Immutable identity: `0550350666d427c74daeb85d5ac7bb353acba5f76956395995311a9c6f063289`
- Existing package SHA-256: `5143b31e7f941363abb851cdf556734a237949370d1afe914febf931a5abae50`
- Package: `Library-Graphics/FreeType-2.13.3-source-review.tar.gz`
- License: FTL OR GPL-2.0-or-later; select FTL. Source notices: `LICENSE.TXT; docs/FTL.TXT`.
- Dependencies: zlib 1.3.1 (approved); libpng; libc.
- Public interface: `FT_Init_FreeType; FT_New_Face; FT_Load_Glyph; FT_Done_Face; FT_Done_FreeType`.
- Contract: Check FT_Error; retain input memory for memory face; glyph slot borrowed and overwritten by next load; face destroyed before library; serialize shared face.
- Source evidence read: `include/freetype/freetype.h; src/base/ftobjs.c; src/base/ftinit.c`.

### fontconfig 2.16.0 — UI
- Upstream: https://www.freedesktop.org/software/fontconfig/release/fontconfig-2.16.0.tar.xz
- Immutable identity: `6a33dc555cc9ba8b10caf7695878ef134eeb36d0af366041f639b1da9b6ed220`
- Existing package SHA-256: `bd7d1dd9c256062b2393f7f0873419bf721d0c95bcf645c83a5c586e54e2cc11`
- Package: `Library-UI/fontconfig-2.16.0-source-review.tar.gz`
- License: MIT-like. Source notices: `COPYING`.
- Dependencies: FreeType; Expat; libc/pthread.
- Public interface: `FcInit; FcFontMatch; FcPatternDestroy; FcConfigDestroy`.
- Contract: Check FcResult and NULL; release owned patterns/config; use explicit admitted font locations; borrowed strings live with pattern; no uncontrolled global teardown.
- Source evidence read: `fontconfig/fontconfig.h; src/fcinit.c; src/fcmatch.c; src/fcpat.c`.

### FriBidi 1.0.16 — UI
- Upstream: https://github.com/fribidi/fribidi.git
- Immutable identity: `68162babff4f39c4e2dc164a5e825af93bda9983`
- Existing package SHA-256: `620e2f277bc1743422654b5658467d06838edac92a081678017ae58ee7c0f4f8`
- Package: `Library-UI/FriBidi-1.0.16-source-review.tar.gz`
- License: LGPL-2.1-or-later. Source notices: `COPYING`.
- Dependencies: libc; bundled Unicode data/generators.
- Public interface: `fribidi_log2vis; fribidi_get_bidi_types`.
- Contract: Use FriBidiChar and valid FriBidiStrIndex count, output arrays sized for count; check return; logical/visual index mapping kept separate from UTF-8 bytes.
- Source evidence read: `lib/fribidi.h; lib/fribidi.c; lib/fribidi-bidi-types.h`.

### HarfBuzz 11.4.1 — UI
- Upstream: https://github.com/harfbuzz/harfbuzz.git
- Immutable identity: `6b285e6e94f0af10c6aa6d31325fd6746aeb2dfe`
- Existing package SHA-256: `5dd239455ca674f6e5800ec8efff634ee48c40c183445c293d39f29ad9328b2a`
- Package: `Library-UI/HarfBuzz-11.4.1-source-review.tar.gz`
- License: Old MIT; individual notices and Unicode data terms. Source notices: `COPYING`.
- Dependencies: FreeType; GLib; native C++ compiler/runtime boundary; libc/libm/pthread.
- Public interface: `hb_shape; hb_buffer_create; hb_buffer_add_utf8; hb_buffer_destroy; hb_font_destroy`.
- Contract: C ABI only; check buffer allocation success; explicit UTF-8 length and item bounds; borrowed glyph arrays invalidated by mutation; manage font/face/blob refs; no C++ types cross boundary.
- Source evidence read: `src/hb.h; src/hb-buffer.h; src/hb-buffer.cc; src/hb-shape.h; src/hb-shape.cc; src/hb-ft.h`.

### pixman 0.44.2 — Graphics
- Upstream: https://cairographics.org/releases/pixman-0.44.2.tar.gz
- Immutable identity: `6349061ce1a338ab6952b92194d1b0377472244208d47ff25bef86fc71973466`
- Existing package SHA-256: `4457709a1e54a3b3429a24dc4a9bf3665ec61074c3158286d7512fa9432571be`
- Package: `Library-Graphics/pixman-0.44.2-source-review.tar.gz`
- License: MIT. Source notices: `COPYING`.
- Dependencies: libc; libm; pthread.
- Public interface: `pixman_image_create_bits; pixman_image_composite32; pixman_image_unref`.
- Contract: Validate width/height/stride, format, pixel extent and allocation overflow; external bits remain live until image release; serialize writes.
- Source evidence read: `pixman/pixman.h; pixman/pixman-image.c; pixman/pixman.c; pixman/pixman-x86.c`.

### Cairo 1.18.4 — Graphics
- Upstream: https://cairographics.org/releases/cairo-1.18.4.tar.xz
- Immutable identity: `445ed8208a6e4823de1226a74ca319d3600e83f6369f99b14265006599c32ccb`
- Existing package SHA-256: `d56e3d11b0c963aafda1e6ac861f6db3025cc8cb168dbd08577a4ddc9109bd77`
- Package: `Library-Graphics/Cairo-1.18.4-source-review.tar.gz`
- License: LGPL-2.1 OR MPL-1.1; select LGPL-2.1. Source notices: `COPYING; COPYING-LGPL-2.1; COPYING-MPL-1.1`.
- Dependencies: pixman; FreeType; Fontconfig; libpng; zlib 1.3.1 (approved); GLib/GObject; libX11; libXext; libXrender; libxcb (render/shm); libc/libm/pthread.
- Public interface: `cairo_create; cairo_image_surface_create; cairo_paint; cairo_status; cairo_surface_destroy; cairo_destroy`.
- Contract: Check cairo_status and surface status including error objects; stride via public API, keep external data live, flush before direct access and mark dirty after modification; serialize shared surface/context.
- Source evidence read: `src/cairo.h; src/cairo.c; src/cairo-image-surface.c; src/cairo-surface.c`.

### gdk-pixbuf 2.42.12 — Graphics
- Upstream: https://download.gnome.org/sources/gdk-pixbuf/2.42/gdk-pixbuf-2.42.12.tar.xz
- Immutable identity: `b9505b3445b9a7e48ced34760c3bcb73e966df3ac94c95a148cb669ab748e3c7`
- Existing package SHA-256: `3b51de6e9ab30248d975dc4843bebf4854dc641bc5ed1728fa7b37959038ff39`
- Package: `Library-Graphics/gdk-pixbuf-2.42.12-source-review.tar.gz`
- License: LGPL-2.1-or-later. Source notices: `COPYING`.
- Dependencies: GLib/GObject/GIO/GModule; libpng; libjpeg-turbo.
- Public interface: `gdk_pixbuf_new_from_file; gdk_pixbuf_get_pixels_with_length; gdk_pixbuf_get_rowstride; gdk_pixbuf_loader_write`.
- Contract: Check GError and NULL; validate decoded dimensions and capacity; rowstride not width*channels; last row may be shorter; reference/unref objects, borrowed pixels invalid after destruction.
- Source evidence read: `gdk-pixbuf/gdk-pixbuf.c; gdk-pixbuf/gdk-pixbuf-io.c; gdk-pixbuf/gdk-pixbuf-loader.c; gdk-pixbuf/gdk-pixbuf-core.h`.

### pango 1.56.4 — UI
- Upstream: https://download.gnome.org/sources/pango/1.56/pango-1.56.4.tar.xz
- Immutable identity: `17065e2fcc5f5a5bdbffc884c956bfc7c451a96e8c4fb2f8ad837c6413cb5a01`
- Existing package SHA-256: `2482e83769dd83498b98d0094937100596b5a805a4bc6ee1ae5f82ac1f8cc1c5`
- Package: `Library-UI/pango-1.56.4-source-review.tar.gz`
- License: LGPL-2.1-or-later. Source notices: `COPYING`.
- Dependencies: GLib/GObject/GIO; FriBidi; HarfBuzz; Cairo; FreeType; Fontconfig; libc/libm.
- Public interface: `pango_layout_set_text; pango_layout_get_cursor_pos; pango_cairo_show_layout`.
- Contract: Valid UTF-8 byte lengths and byte indices; Pango units and pixel units distinct; use GObject ownership and font/layout lifetime; avoid concurrent mutable layout use.
- Source evidence read: `pango/pango-layout.h; pango/pango-layout.c; pango/pangocairo.h; pango/pangocairo-render.c`.

### dbus 1.14.10 — Platform
- Upstream: https://dbus.freedesktop.org/releases/dbus/dbus-1.14.10.tar.xz
- Immutable identity: `ba1f21d2bd9d339da2d4aa8780c09df32fea87998b73da24f49ab9df1e36a50f`
- Existing package SHA-256: `2c0e25f42de8b19c9d79a0cc6825450703ba1f214f00317893edff7ba27b4562`
- Package: `Library-Platform/dbus-1.14.10-source-review.tar.gz`
- License: AFL-2.1 OR GPL-2.0-or-later; file-specific GPL-only utilities not included in shared API scope. Source notices: `COPYING`.
- Dependencies: Expat; libc/pthread; Linux sockets; X11 session interface if enabled.
- Public interface: `dbus_bus_get; dbus_message_new_method_call; dbus_message_unref; dbus_connection_unref`.
- Contract: Initialize threading before multi-thread access; check DBusError/NULL; reference messages and shared connections; no blocking main UI loop; local bus only within approved product boundary.
- Source evidence read: `dbus/dbus-bus.h; dbus/dbus-bus.c; dbus/dbus-message.h; dbus/dbus-connection.h`.

### at-spi2-core 2.52.0 — Platform
- Upstream: https://download.gnome.org/sources/at-spi2-core/2.52/at-spi2-core-2.52.0.tar.xz
- Immutable identity: `0ac3fc8320c8d01fa147c272ba7fa03806389c6b03d3c406d0823e30e35ff5ab`
- Existing package SHA-256: `29ef6a7f7d92e525c7c83b186f94fa0de976135a57a0515d4447e245a01ccac3`
- Package: `Library-Platform/at-spi2-core-2.52.0-source-review.tar.gz`
- License: LGPL-2.1-or-later. Source notices: `COPYING`.
- Dependencies: GLib/GObject/GIO/GModule; D-Bus; libxml2; libX11; libXtst; libXi; libc.
- Public interface: `atk_object_get_name; atk_object_get_role; atspi_init; atspi_exit; atk_bridge_adaptor_init`.
- Contract: GObject refs and borrowed strings; D-Bus errors and asynchronous lifetime; accessibility service is local desktop facility; keep bridge and registry in same pinned source package.
- Source evidence read: `atk/atkobject.h; atk/atkobject.c; atspi/atspi-misc.h; atspi/atspi-misc.c; atk-adaptor/bridge.h`.

### libepoxy 1.5.10 — Platform
- Upstream: https://github.com/anholt/libepoxy.git
- Immutable identity: `c84bc9459357a40e46e2fec0408d04fbdde2c973`
- Existing package SHA-256: `17352dc50877fb408330764bdca84be8feaab795548096d376852226cc3e26ff`
- Package: `Library-Platform/libepoxy-1.5.10-source-review.tar.gz`
- License: MIT. Source notices: `COPYING`.
- Dependencies: libX11; libc/dl; existing OS GL/GLX/EGL provider and headers.
- Public interface: `epoxy_has_gl_extension; epoxy_has_glx_extension; epoxy_gl_version`.
- Contract: Require valid current context for GL calls; query extensions/version; keep context/thread ownership; no unsupported GL feature assumptions. Existing dispatch and registry retained.
- Source evidence read: `include/epoxy/gl.h; include/epoxy/glx.h; src/dispatch_common.c; src/dispatch_glx.c; meson.build`.

### libxkbcommon 1.8.0 — Platform
- Upstream: https://github.com/xkbcommon/libxkbcommon.git
- Immutable identity: `76740e0c4583ae49675e7ba8213d31ee09aa00d2`
- Existing package SHA-256: `0736dc0b12ce4fda063ad851f69ae20810539242063c1155fcbd100a1c7be5c7`
- Package: `Library-Platform/libxkbcommon-1.8.0-source-review.tar.gz`
- License: MIT-like; component notices preserved. Source notices: `LICENSE`.
- Dependencies: libc; libxcb and xcb-xkb for X11 API; optional libxml2 for registry; existing XKB platform data for names-based maps.
- Public interface: `xkb_context_new; xkb_keymap_new_from_string; xkb_state_update_key; xkb_state_unref`.
- Contract: Check NULL; refs for context/keymap/state; keycodes and state transitions follow selected keymap; UTF-8 output size check; OS XKB configuration not a bundled EONVIUM language resource.
- Source evidence read: `include/xkbcommon/xkbcommon.h; src/context.c; src/keymap.c; src/state.c`.

### libX11 1.8.12 — Platform
- Upstream: https://www.x.org/releases/individual/lib/libX11-1.8.12.tar.xz
- Immutable identity: `fa026f9bb0124f4d6c808f9aef4057aad65e7b35d8ff43951cef0abe06bb9a9a`
- Existing package SHA-256: `386a3164eaf6064bebd72871c4b3b3c4ed3e16cbb8f6c39aadac8250f6aadd48`
- Package: `Library-Platform/libX11-1.8.12-source-review.tar.gz`
- License: MIT/X11 family; component-specific notices preserved. Source notices: `COPYING`.
- Dependencies: libxcb; xorgproto; xtrans; libc/pthread; X11 server.
- Public interface: `XOpenDisplay; XNextEvent; XCloseDisplay; XFree`.
- Contract: Check Display and status; XInitThreads before other Xlib calls if multiple threads use Xlib; respect Xlib/XCB event ownership; XFree returned owned buffers.
- Source evidence read: `include/X11/Xlib.h; src/OpenDis.c; src/NextEvent.c; src/ClDisplay.c`.

### libXext 1.3.6 — Platform
- Upstream: https://www.x.org/releases/individual/lib/libXext-1.3.6.tar.xz
- Immutable identity: `edb59fa23994e405fdc5b400afdf5820ae6160b94f35e3dc3da4457a16e89753`
- Existing package SHA-256: `8b7d8f119265c1a05493524dd9dbc92ac05772ac113214b46cb90fd8c2ae75d1`
- Package: `Library-Platform/libXext-1.3.6-source-review.tar.gz`
- License: MIT/X11 family; component-specific notices preserved. Source notices: `COPYING`.
- Dependencies: libX11; xorgproto.
- Public interface: `XShmQueryExtension; XSyncQueryExtension`.
- Contract: Check server extension and result; shared-memory ownership and detachment; X resource lifetime tied to Display.
- Source evidence read: `include/X11/extensions/XShm.h; include/X11/extensions/sync.h; src/XShm.c; src/XSync.c`.

### libXrender 0.9.12 — Platform
- Upstream: https://www.x.org/releases/individual/lib/libXrender-0.9.12.tar.xz
- Immutable identity: `b832128da48b39c8d608224481743403ad1691bf4e554e4be9c174df171d1b97`
- Existing package SHA-256: `0f36770e5b9839b896d511ad7812aea23ef80d62a92fb96909c3068d196e89bd`
- Package: `Library-Platform/libXrender-0.9.12-source-review.tar.gz`
- License: MIT/X11 family; component-specific notices preserved. Source notices: `COPYING`.
- Dependencies: libX11; xorgproto.
- Public interface: `XRenderQueryExtension; XRenderCreatePicture; XRenderFreePicture`.
- Contract: Check extension/format; free server pictures before closing display.
- Source evidence read: `include/X11/extensions/Xrender.h; src/Picture.c`.

### libXi 1.8.2 — Platform
- Upstream: https://www.x.org/releases/individual/lib/libXi-1.8.2.tar.xz
- Immutable identity: `d0e0555e53d6e2114eabfa44226ba162d2708501a25e18d99cfb35c094c6c104`
- Existing package SHA-256: `7abdbbc397460e4a000612fc5e6c7756ed5cb5fbf5f0550af50851500156730b`
- Package: `Library-Platform/libXi-1.8.2-source-review.tar.gz`
- License: MIT/X11 family; component-specific notices preserved. Source notices: `COPYING`.
- Dependencies: libX11; libXext; libXfixes headers; xorgproto.
- Public interface: `XIQueryVersion; XISelectEvents; XIQueryDevice; XIFreeDeviceInfo`.
- Contract: Negotiate version; bound masks and arrays; XIFreeDeviceInfo for results; display ownership.
- Source evidence read: `include/X11/extensions/XInput2.h; src/XIQueryDevice.c`.

### libXrandr 1.5.4 — Platform
- Upstream: https://www.x.org/releases/individual/lib/libXrandr-1.5.4.tar.xz
- Immutable identity: `1ad5b065375f4a85915aa60611cc6407c060492a214d7f9daf214be752c3b4d3`
- Existing package SHA-256: `7cd6f162e55c9bafdce28b784918a586d11fb3e5af2f3aa15e0669411ae9acce`
- Package: `Library-Platform/libXrandr-1.5.4-source-review.tar.gz`
- License: MIT/X11 family; component-specific notices preserved. Source notices: `COPYING`.
- Dependencies: libX11; libXext; libXrender; xorgproto.
- Public interface: `XRRQueryVersion; XRRGetScreenResources; XRRFreeScreenResources`.
- Contract: Check extension/version; own/free resources and validate counts.
- Source evidence read: `include/X11/extensions/Xrandr.h; src/XrrScreen.c`.

### libXfixes 6.0.1 — Platform
- Upstream: https://www.x.org/releases/individual/lib/libXfixes-6.0.1.tar.xz
- Immutable identity: `b695f93cd2499421ab02d22744458e650ccc88c1d4c8130d60200213abc02d58`
- Existing package SHA-256: `33b70335b128c6a17cc3d9169ec33d04415a6cb49297ff408c0e2d6ef9fa0582`
- Package: `Library-Platform/libXfixes-6.0.1-source-review.tar.gz`
- License: MIT/X11 family; component-specific notices preserved. Source notices: `COPYING`.
- Dependencies: libX11; xorgproto.
- Public interface: `XFixesQueryVersion; XFixesCreateRegion; XFixesDestroyRegion`.
- Contract: Check extension; region count and server object lifetime; use XFree for allocated results.
- Source evidence read: `include/X11/extensions/Xfixes.h; src/Region.c`.

### libXcursor 1.2.3 — Platform
- Upstream: https://www.x.org/releases/individual/lib/libXcursor-1.2.3.tar.xz
- Immutable identity: `fde9402dd4cfe79da71e2d96bb980afc5e6ff4f8a7d74c159e1966afb2b2c2c0`
- Existing package SHA-256: `3503f367dedab2cdda6d28653abd7dfbb4e6b50bd15aeb6f7082a7d96f8d2666`
- Package: `Library-Platform/libXcursor-1.2.3-source-review.tar.gz`
- License: MIT/X11 family; component-specific notices preserved. Source notices: `COPYING`.
- Dependencies: libX11; libXrender; libXfixes; xorgproto.
- Public interface: `XcursorImageCreate; XcursorImageDestroy; XcursorImageLoadCursor`.
- Contract: Check dimensions/allocation and free image and cursor by matching APIs; use platform or admitted cursor data.
- Source evidence read: `include/X11/Xcursor/Xcursor.h; src/cursor.c`.

### libXtst 1.2.5 — Platform
- Upstream: https://www.x.org/releases/individual/lib/libXtst-1.2.5.tar.xz
- Immutable identity: `b50d4c25b97009a744706c1039c598f4d8e64910c9fde381994e1cae235d9242`
- Existing package SHA-256: `172391df270259972e21de0a8f0adf6de0f4b154acad2cb1b46d575896442440`
- Package: `Library-Platform/libXtst-1.2.5-source-review.tar.gz`
- License: MIT/X11 family; component-specific notices preserved. Source notices: `COPYING`.
- Dependencies: libX11; libXext; libXi; xorgproto.
- Public interface: `XTestQueryExtension; XTestFakeKeyEvent`.
- Contract: Check extension and status; only scoped local accessibility operations, no autonomous input injection authorization.
- Source evidence read: `include/X11/extensions/XTest.h; src/XTest.c`.

### libXinerama 1.1.5 — Platform
- Upstream: https://www.x.org/releases/individual/lib/libXinerama-1.1.5.tar.xz
- Immutable identity: `5094d1f0fcc1828cb1696d0d39d9e866ae32520c54d01f618f1a3c1e30c2085c`
- Existing package SHA-256: `a9bcd1f1d7c84f7824ff3ce2db7f6d544f3902c78a0d2072eaa28f0b347a501d`
- Package: `Library-Platform/libXinerama-1.1.5-source-review.tar.gz`
- License: MIT/X11 family; component-specific notices preserved. Source notices: `COPYING`.
- Dependencies: libX11; libXext; xorgproto.
- Public interface: `XineramaIsActive; XineramaQueryScreens`.
- Contract: Check active status, count and pointer; XFree result.
- Source evidence read: `include/X11/extensions/Xinerama.h; src/Xinerama.c`.

### libXau 1.0.12 — Platform
- Upstream: https://www.x.org/releases/individual/lib/libXau-1.0.12.tar.xz
- Immutable identity: `74d0e4dfa3d39ad8939e99bda37f5967aba528211076828464d2777d477fc0fb`
- Existing package SHA-256: `b2e60ea0a556c04a3183a4fdd7c5b03d8c45e38f7332fea28d7520728b7c25ef`
- Package: `Library-Platform/libXau-1.0.12-source-review.tar.gz`
- License: MIT/X11 family; component-specific notices preserved. Source notices: `COPYING`.
- Dependencies: xorgproto; libc.
- Public interface: `XauGetAuthByAddr; XauDisposeAuth`.
- Contract: Bound explicit length fields; free Xauth; do not log credentials.
- Source evidence read: `include/X11/Xauth.h; AuGetAddr.c; AuDispose.c`.

### libXdmcp 1.1.5 — Platform
- Upstream: https://www.x.org/releases/individual/lib/libXdmcp-1.1.5.tar.xz
- Immutable identity: `d8a5222828c3adab70adf69a5583f1d32eb5ece04304f7f8392b6a353aa2228c`
- Existing package SHA-256: `f324192671e4c1f792347f4cea1acf1d604d58e14c62db473c6de6be296f99f0`
- Package: `Library-Platform/libXdmcp-1.1.5-source-review.tar.gz`
- License: MIT/X11 family; component-specific notices preserved. Source notices: `COPYING`.
- Dependencies: xorgproto; libc.
- Public interface: `XdmcpReadARRAY8; XdmcpDisposeARRAY8`.
- Contract: Validate lengths/packet bounds; matching dispose and buffer ownership.
- Source evidence read: `include/X11/Xdmcp.h; Read.c`.

### libxcb 1.17.0 — Platform
- Upstream: https://xcb.freedesktop.org/dist/libxcb-1.17.0.tar.xz
- Immutable identity: `599ebf9996710fea71622e6e184f3a8ad5b43d0e5fa8c4e407123c88a59a6d55`
- Existing package SHA-256: `9f93b6ff89604acc434b02dc2441e22376ed593074ff05ed12e87045cc88dabd`
- Package: `Library-Platform/libxcb-1.17.0-source-review.tar.gz`
- License: MIT/X11 family; component-specific notices preserved. Source notices: `COPYING`.
- Dependencies: libXau; libXdmcp; xcb-proto (generation); libc/pthread.
- Public interface: `xcb_connect; xcb_connection_has_error; xcb_disconnect; xcb_wait_for_event`.
- Contract: Check connection error even on non-NULL pointer; check reply/error, free reply/event buffers; serialize event ownership with Xlib.
- Source evidence read: `src/xcb.h; src/xcb_conn.c; src/xcb_in.c; src/xcb_out.c`.

### xorgproto 2024.1 — Platform
- Upstream: https://www.x.org/releases/individual/proto/xorgproto-2024.1.tar.xz
- Immutable identity: `372225fd40815b8423547f5d890c5debc72e88b91088fbfb13158c20495ccb59`
- Existing package SHA-256: `08789ebda565246a857e14b6cc617d61b825ab1133aeec523e8d03184b437ded`
- Package: `Library-Platform/xorgproto-2024.1-source-review.tar.gz`
- License: MIT/X11 family; component-specific notices preserved. Source notices: `COPYING-videoproto; COPYING-damageproto; COPYING-fixesproto; COPYING-dri2proto; COPYING-compositeproto; COPYING-evieproto; COPYING-x11proto; COPYING-xextproto; COPYING-applewmproto; COPYING-bigreqsproto; COPYING-xcmiscproto; COPYING-pmproto; COPYING-scrnsaverproto; COPYING-presentproto; COPYING-randrproto; COPYING-windowswmproto; COPYING-glproto; COPYING-xwaylandproto; COPYING-dmxproto; COPYING-xf86bigfontproto; COPYING-renderproto; COPYING-fontcacheproto; COPYING-xf86driproto; COPYING-xf86dgaproto; COPYING-recordproto; COPYING-xf86vidmodeproto; COPYING-lg3dproto; COPYING-kbproto; COPYING-inputproto; COPYING-printproto; COPYING-fontsproto; COPYING-xf86miscproto; COPYING-xineramaproto; COPYING-dri3proto; COPYING-trapproto; COPYING-xf86rushproto; COPYING-resourceproto`.
- Dependencies: build headers only.
- Public interface: `X11 protocol headers`.
- Contract: No separate runtime library; protocol types/widths governed by upstream headers.
- Source evidence read: `meson.build; include/X11/Xproto.h; include/X11/X.h`.

### xcb-proto 1.17.0 — Platform
- Upstream: https://xcb.freedesktop.org/dist/xcb-proto-1.17.0.tar.xz
- Immutable identity: `2c1bacd2110f4799f74de6ebb714b94cf6f80fb112316b1219480fd22562148c`
- Existing package SHA-256: `f7b10ea7b9ba93fb474bed9f921c867ed639fb010930a28feae93ed167460b25`
- Package: `Library-Platform/xcb-proto-1.17.0-source-review.tar.gz`
- License: MIT/X11 family; component-specific notices preserved. Source notices: `COPYING`.
- Dependencies: Python build-time generator inputs only.
- Public interface: `XML protocol descriptions; xcbgen`.
- Contract: No product Python runtime; use exact XML and generator inputs with pinned libxcb.
- Source evidence read: `configure.ac; src/xproto.xml; xcbgen/state.py`.

### xtrans 1.5.2 — Platform
- Upstream: https://www.x.org/releases/individual/lib/xtrans-1.5.2.tar.xz
- Immutable identity: `5c5cbfe34764a9131d048f03c31c19e57fb4c682d67713eab6a65541b4dff86c`
- Existing package SHA-256: `6818cc3f92b1aada7e64d01cef0229ef168e9dcd076fb7081af9485e348cc2d9`
- Package: `Library-Platform/xtrans-1.5.2-source-review.tar.gz`
- License: MIT/X11 family; component-specific notices preserved. Source notices: `COPYING`.
- Dependencies: libc; platform sockets; build-time C transport source included by Xlib.
- Public interface: `Xtrans transport headers/source (upstream internal build input, not product ABI)`.
- Contract: No independent shared library; preserve socket errors and internal upstream ownership; product uses Xlib public API.
- Source evidence read: `Xtrans.h; Xtrans.c; Xtranssock.c`.

### gtk 3.24.52 — UI
- Upstream: https://download.gnome.org/sources/gtk/3.24/gtk-3.24.52.tar.xz
- Immutable identity: `80931fa472a77b9a164f6740e3c0b444fac6770054632d35a7ff9d679e5e7b9f`
- Existing package SHA-256: `da891a6abd17790cfe41c3f03b6de7b1585e11fb655d293c043ed0a16a1cb47a`
- Package: `Library-UI/gtk-3.24.52-source-review.tar.gz`
- License: LGPL-2.1-or-later. Source notices: `COPYING`.
- Dependencies: GLib/GObject/GIO/GModule; Cairo/cairo-gobject; Pango/pangoft2/pangocairo; FriBidi; GDK-Pixbuf; ATK/ATK bridge (AT-SPI2); libepoxy; FreeType; Fontconfig; libX11; libXext; libXi; libXrandr; libXrender; libXcursor; libXfixes; libXinerama; OS X11/GLX/EGL facilities.
- Public interface: `gtk_init_check; gtk_text_buffer_set_text; gtk_text_buffer_get_text; gtk_tree_view_new; gtk_im_context_filter_keypress; gtk_widget_destroy`.
- Contract: Main UI thread; check initialization; GObject references/floating ownership and signal disconnect; UTF-8 byte lengths/valid GtkTextIter lifetime; release returned text with g_free; GL context current on correct thread; no runtime capability claims.
- Source evidence read: `gtk/gtkmain.c; gtk/gtktextbuffer.c; gtk/gtktreeview.c; gtk/gtkimcontext.c; gtk/gtkwidget.c; gdk/x11/gdkglcontext-x11.c; gdk/meson.build; meson.build`.

## Final approval and publication
OwnerApproval=OWNER_APPROVED 2026-12-15; Scope=EONVIUM_COMMON. All 35 identified packages approved. Preserve existing upstream OpenGL/GLSL capabilities and the Owner-authorized build-tool boundary. The SHA256 register field for this batch records the existing source-review package SHA-256, not a hash of the expanded Git tree. Original upstream identity and package provenance remain recorded. Existing identical published source trees are reused. For new source publications, standalone passive font/model/dictionary test assets are excluded from the public mirror and listed in LOCAL-ONLY-FIXTURES.txt when applicable; original local source packages and those files remain unchanged. The approved native X11 profile does not require those excluded test, benchmark, WASM example or Win32 font assets. Published paths and commits are resolved on the Owner PC and registered only after successful source publication. No prior record is overwritten.

Remaining LASR PCM-to-MEL, FW tokenizer/detokenizer and FireRedONNX retain their separate pending status; seven additional Whisper models deferred.
