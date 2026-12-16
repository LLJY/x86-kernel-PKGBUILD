# Maintainer: Lucas Lee Jing Yi <lucasleeeeeeeee@gmail.com>

pkgbase=linux-duality
pkgname=("${pkgbase}" "${pkgbase}-headers")
pkgrel=9
pkgver=7.3.8
_build_flags=(ARCH=x86_64 LLVM=1 LLVM_IAS=1 LOCALVERSION=-Duality)
_basepkgdesc="Duality Linux kernel (CachyOS EEVDF, Clang)"
pkgdesc="${_basepkgdesc}"
arch=('x86_64')
url="https://github.com/LLJY/x86-kernel"
license=('GPL2')
makedepends=(
    'base-devel' 'bc' 'pahole' 'git'
    'kmod' 'inetutils' 'cpio' 'perl'
    'clang' 'lld' 'llvm'
)
options=(!strip)

source=("${pkgbase}.preset")
sha256sums=('754ddad0aadd7a58148d076788d489a0958c0e30d89460aa1946b249b2fb429d')
if [[ -z ${DUALITY_SOURCE_DIR:-} ]]; then
    source+=("git+https://github.com/LLJY/x86-kernel.git#branch=7.3")
    sha256sums+=('SKIP')
fi

pkgver() {
    make -sC x86-kernel "${_build_flags[@]}" kernelversion
}

prepare() {
    # An absolute local checkout allows testing an unpublished branch.
    if [[ -n ${DUALITY_SOURCE_DIR:-} ]]; then
        [[ $DUALITY_SOURCE_DIR = /* && -f $DUALITY_SOURCE_DIR/arch/x86/configs/duality_defconfig ]] || return 1
        mkdir x86-kernel || return 1
        (set -o pipefail; tar -C "$DUALITY_SOURCE_DIR" --exclude=./.git -cf - . | tar -C x86-kernel -xf -) || return 1
    fi
    cd x86-kernel
    make "${_build_flags[@]}" duality_defconfig || return 1
    case ${DUALITY_PROFILE:-framework} in
        framework)
            make "${_build_flags[@]}" duality-framework.config || return 1
            local feature
            for feature in MHX370 DRM_AMDGPU DRM_ACCEL_AMDXDNA AMD_PMF; do
                grep -qx "CONFIG_$feature=y" .config || {
                    echo "Framework requires CONFIG_$feature=y" >&2
                    return 1
                }
            done ;;
        generic)   grep -qx CONFIG_X86_64_VERSION=3 .config || return 1 ;;
        *) echo 'DUALITY_PROFILE must be framework or generic' >&2; return 1 ;;
    esac
    if [[ ${DUALITY_DEBUG:-0} = 1 ]]; then
        make "${_build_flags[@]}" duality-debug.config || return 1
        grep -qx CONFIG_LTO_NONE=y .config || return 1
    else
        if [[ ${DUALITY_PROFILE:-framework} = framework ]]; then
            make "${_build_flags[@]}" duality-release.config || return 1
            if grep -E '^CONFIG_(DEBUG_FS|FUNCTION_GRAPH_TRACER|FPROBE|KPROBES|DYNAMIC_DEBUG|TRACER_SNAPSHOT)=[ym]$' .config; then
                echo 'Unexpected debug or probe facility in release config' >&2
                return 1
            fi
            for feature in SCHED_CLASS_EXT TRACING FUNCTION_TRACER DYNAMIC_FTRACE FTRACE_SYSCALLS BPF_EVENTS KALLSYMS_ALL; do
                grep -qx "CONFIG_$feature=y" .config || {
                    echo "Framework release requires CONFIG_$feature=y" >&2
                    return 1
                }
            done
        fi
        grep -qx CONFIG_LTO_CLANG_THIN=y .config || return 1
    fi
}

build() {
    cd x86-kernel
    make "${_build_flags[@]}" all
}

# --- PACKAGE ---
# Built-in drivers probe before the real root is mounted. Strict host-only
# dracut configurations may explicitly omit the modular GPU and NPU drivers.
_install_framework_firmware() {
    local conf="$pkgdir/usr/lib/dracut/dracut.conf.d/90-duality-framework.conf"
    install -Dm644 /dev/null "$conf"
    cat > "$conf" <<'EOF'
if [[ ${kernel:-} == *-Duality ]]; then
    for fw in /usr/lib/firmware/amdgpu/{gc_11_5_0_*,psp_14_0_0_*,dcn_3_5_dmcub,sdma_6_1_0,vcn_4_0_5,vpe_6_1_0,umsch_mm_4_0_0}.bin* \
              /usr/lib/firmware/amdnpu/17f0_10/npu{,_7}.sbin{,.zst,.xz} \
              /usr/lib/firmware/amdtee/*.bin*; do
        [[ -f $fw ]] && install_items+=" $fw "
    done
    unset fw
fi
EOF
}

package_linux-duality() {
    pkgdesc="${_basepkgdesc} kernel and modules"
    depends=(
        'coreutils' 'linux-firmware' 'kmod'
    )
    optdepends=(
       'mkinitcpio: Default Arch initramfs generator (needed for system hook / preset support)'
       'dracut: Alternative initramfs generator (user must configure hooks/trigger)'
    )
    provides=("linux=${pkgver}" "linux-mainline=${pkgver}")
    conflicts=('linux-duality')
    backup=('etc/mkinitcpio.d/linux-duality.preset')
    install=${pkgbase}.install

    local _pkgbase="${pkgbase}"
    local _kernelfullver_real
    local _modules_dir

    cd "x86-kernel"
    _kernelfullver_real=$(<include/config/kernel.release)
    _modules_dir="${pkgdir}/usr/lib/modules/${_kernelfullver_real}"
    if grep -qx CONFIG_MHX370=y .config; then
        _install_framework_firmware
    fi

    # Install kernel modules
    make "${_build_flags[@]}" INSTALL_MOD_PATH="${pkgdir}/usr" INSTALL_MOD_STRIP=1 modules_install

    # Headers package owns the build/source links and build tree.
    rm -f "${_modules_dir}/build" "${_modules_dir}/source"

    # --- Create and populate pkgbase file this will ensure dracut and mkinitcpio hooks run correctly---
    install -Dm644 /dev/null "${_modules_dir}/pkgbase"
    echo "${_pkgbase}" > "${_modules_dir}/pkgbase"
    # --- End pkgbase file creation ---

    # Dracut expects the kernel image in the module directory.
    install -Dm644 "arch/x86_64/boot/bzImage" "${_modules_dir}/vmlinuz"

    # Install files to /boot
    install -Dm644 "arch/x86_64/boot/bzImage" "${pkgdir}/boot/vmlinuz-${pkgname}"
    install -Dm644 "System.map" "${pkgdir}/boot/System.map-${pkgname}"
    install -Dm644 ".config" "${pkgdir}/boot/config-${pkgname}"

    # Install mkinitcpio preset (Useful for mkinitcpio users, ignored by dracut users)
    install -Dm644 "../${pkgname}.preset" "${pkgdir}/etc/mkinitcpio.d/${pkgname}.preset"
    sed -i -e "s|%PKGNAME%|${pkgname}|g" \
           -e "s|%KERNELVER%|${_kernelfullver_real}|g" \
           "${pkgdir}/etc/mkinitcpio.d/${pkgname}.preset"

    install -Dm644 COPYING "${pkgdir}/usr/share/licenses/${pkgname}/COPYING"
}

package_linux-duality-headers() {
    pkgdesc="Headers and scripts for building modules for the ${_basepkgdesc} kernel"
    depends=(
        "${pkgbase}=${pkgver}-${pkgrel}"
        'binutils' 'glibc' 'libelf' 'openssl' 'pahole' 'xxhash' 'zlib' 'zstd'
    )
    provides=("linux-headers=${pkgver}")
    conflicts=()
    backup=()
    install=

    cd "x86-kernel"
    local _kernelfullver_real
    _kernelfullver_real=$(<include/config/kernel.release)
    local _builddir="${pkgdir}/usr/lib/modules/${_kernelfullver_real}/build"

    echo "Installing build files..."
    install -Dt "${_builddir}" -m644 .config Makefile Module.symvers System.map vmlinux
    install -Dt "${_builddir}/kernel" -m644 kernel/Makefile
    install -Dt "${_builddir}/arch/x86" -m644 arch/x86/Makefile
    install -Dt "${_builddir}/arch/x86/cpu-profiles" -m644 arch/x86/cpu-profiles/*.mk
    install -Dt "${_builddir}/lib/lz4" -m644 lib/lz4/*.h
    # External modules must use the same compiler as the ThinLTO kernel.
    sed -i '1i LLVM ?= 1' "${_builddir}/Makefile"
    cp -t "${_builddir}" -a scripts
    ln -srt "${_builddir}" "${_builddir}/scripts/gdb/vmlinux-gdb.py"

    # Required when STACK_VALIDATION/objtool and BTF module builds are enabled.
    install -Dt "${_builddir}/tools/objtool" tools/objtool/objtool
    if [ -f tools/bpf/resolve_btfids/resolve_btfids ]; then
        install -Dt "${_builddir}/tools/bpf/resolve_btfids" tools/bpf/resolve_btfids/resolve_btfids
    fi

    echo "Installing headers..."
    cp -t "${_builddir}" -a include
    cp -t "${_builddir}/arch/x86" -a arch/x86/include
    install -Dt "${_builddir}/arch/x86/kernel" -m644 arch/x86/kernel/asm-offsets.s
    install -Dt "${_builddir}/drivers/md" -m644 drivers/md/*.h
    install -Dt "${_builddir}/net/mac80211" -m644 net/mac80211/*.h

    # Headers required by some out-of-tree media drivers.
    install -Dt "${_builddir}/drivers/media/i2c" -m644 drivers/media/i2c/msp3400-driver.h
    install -Dt "${_builddir}/drivers/media/usb/dvb-usb" -m644 drivers/media/usb/dvb-usb/*.h
    install -Dt "${_builddir}/drivers/media/dvb-frontends" -m644 drivers/media/dvb-frontends/*.h
    install -Dt "${_builddir}/drivers/media/tuners" -m644 drivers/media/tuners/*.h
    install -Dt "${_builddir}/drivers/iio/common/hid-sensors" -m644 drivers/iio/common/hid-sensors/*.h

    echo "Installing Kconfig files..."
    find . -name 'Kconfig*' -exec install -Dm644 {} "${_builddir}/{}" \;

    echo "Installing unstripped VDSO..."
    make "${_build_flags[@]}" INSTALL_MOD_PATH="${pkgdir}/usr" vdso_install link=

    echo "Removing unneeded architectures..."
    local _arch
    for _arch in "${_builddir}"/arch/*/; do
        [[ ${_arch} = */x86/ ]] && continue
        rm -r "${_arch}"
    done

    echo "Removing documentation and broken symlinks..."
    rm -rf "${_builddir}/Documentation"
    find -L "${_builddir}" -type l -printf 'Removing %P\n' -delete

    echo "Removing loose objects..."
    find "${_builddir}" -type f -name '*.o' -printf 'Removing %P\n' -delete

    echo "Stripping build tools..."
    local _file
    while read -rd '' _file; do
        case "$(file -Sib "${_file}")" in
            application/x-sharedlib\;*)      strip -v ${STRIP_SHARED} "${_file}" ;;
            application/x-archive\;*)        strip -v ${STRIP_STATIC} "${_file}" ;;
            application/x-executable\;*)     strip -v ${STRIP_BINARIES} "${_file}" ;;
            application/x-pie-executable\;*) strip -v ${STRIP_SHARED} "${_file}" ;;
        esac
    done < <(find "${_builddir}" -type f -perm -u+x ! -name vmlinux -print0)

    echo "Stripping vmlinux..."
    strip -v ${STRIP_STATIC} "${_builddir}/vmlinux"

    echo "Adding source symlink..."
    mkdir -p "${pkgdir}/usr/src"
    ln -sr "${_builddir}" "${pkgdir}/usr/src/${pkgbase}"
    ln -sr "${_builddir}" "${pkgdir}/usr/lib/modules/${_kernelfullver_real}/source"
}
