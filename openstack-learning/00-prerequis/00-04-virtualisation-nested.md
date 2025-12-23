# Virtualisation Nested et KVM

## Introduction

La virtualisation nested (ou imbriquée) est la capacité d'exécuter un hyperviseur à l'intérieur d'une machine virtuelle. Dans le contexte d'OpenStack sur serveur dédié, cette notion est cruciale car Nova utilise KVM/QEMU pour créer les instances. Sur un serveur bare-metal Hetzner, vous avez un accès direct au matériel, donc KVM fonctionne nativement avec les extensions de virtualisation hardware (Intel VT-x ou AMD-V).

Cependant, si vous déployez d'abord OpenStack dans une VM de test (par exemple sur votre laptop), ou si vous voulez que vos instances OpenStack puissent elles-mêmes exécuter des VMs (nested virtualization), alors l'activation explicite de nested KVM devient nécessaire. Cette configuration est également pertinente pour les clusters Kubernetes qui utilisent des technologies comme KubeVirt.

Sur les serveurs dédiés Hetzner, les processeurs AMD Ryzen et Intel Xeon supportent nativement la virtualisation. La nested virtualization est généralement activée par défaut sur les kernels récents, mais il est important de vérifier et comprendre cette configuration pour éviter des erreurs de type "No valid host was found" lors de la création d'instances.

## Prérequis

- [[openstack-learning/00-prerequis/00-03-preparation-os-base]] - Ubuntu Server installé et configuré

## Points à Apprendre

### [[Extensions CPU virtualisation]]
- Intel VT-x et VT-d
- AMD-V et AMD-Vi (IOMMU)
- Détection et vérification

### [[Configuration KVM]]
- Module kvm et kvm_intel/kvm_amd
- Paramètres nested
- Permissions et groupes

### [[QEMU et libvirt]]
- Installation et configuration
- Relation avec Nova
- Debugging

### [[Performance virtualisation]]
- Hugepages pour les VMs
- CPU pinning
- NUMA awareness

## Architecture de Virtualisation

```mermaid
graph TB
    subgraph "Serveur Hetzner (Bare-Metal)"
        CPU[CPU AMD Ryzen / Intel Xeon<br>Extensions VT-x ou AMD-V]

        subgraph "Linux Host"
            KVM[Module KVM]
            QEMU[QEMU]
            LIBVIRT[libvirtd]

            subgraph "OpenStack"
                NOVA_COMPUTE[Nova Compute]

                subgraph "Instance VM Level 1"
                    VM1[Instance OpenStack<br>Guest OS]

                    subgraph "Nested VM Level 2 (optionnel)"
                        NESTED[VM dans VM<br>KubeVirt, etc.]
                    end
                end
            end
        end
    end

    CPU --> KVM
    KVM --> QEMU
    QEMU --> LIBVIRT
    LIBVIRT --> NOVA_COMPUTE
    NOVA_COMPUTE --> VM1
    VM1 -.->|Si nested activé| NESTED
```

## Commandes de Vérification

### Vérifier le support CPU

```bash
# Vérifier les flags de virtualisation
# Intel: vmx, AMD: svm
grep -E "(vmx|svm)" /proc/cpuinfo | head -1

# Version plus lisible
egrep -c '(vmx|svm)' /proc/cpuinfo
# Résultat > 0 = virtualisation supportée

# Détails complets du CPU
lscpu | grep -E "Virtualization|Model name|CPU\(s\)"
```

### Vérifier les modules KVM

```bash
# Lister les modules KVM chargés
lsmod | grep kvm

# Résultat attendu (Intel):
# kvm_intel    xxx  0
# kvm          xxx  1 kvm_intel

# Résultat attendu (AMD):
# kvm_amd      xxx  0
# kvm          xxx  1 kvm_amd

# Vérifier si KVM est fonctionnel
ls -la /dev/kvm
# crw-rw---- 1 root kvm 10, 232 date /dev/kvm
```

### Vérifier nested virtualization

```bash
# Pour Intel
cat /sys/module/kvm_intel/parameters/nested
# Y = activé, N = désactivé

# Pour AMD
cat /sys/module/kvm_amd/parameters/nested
# 1 = activé, 0 = désactivé

# Vérification avec virsh (si libvirt installé)
virsh capabilities | grep -i nested
```

## Activation de Nested Virtualization

### Configuration permanente

```bash
# Créer le fichier de configuration
# Pour Intel:
echo "options kvm_intel nested=1" | sudo tee /etc/modprobe.d/kvm.conf

# Pour AMD:
echo "options kvm_amd nested=1" | sudo tee /etc/modprobe.d/kvm.conf

# Recharger les modules (nécessite que aucune VM ne tourne)
sudo modprobe -r kvm_intel  # ou kvm_amd
sudo modprobe kvm_intel     # ou kvm_amd

# Vérifier
cat /sys/module/kvm_intel/parameters/nested
```

### Installation des outils de virtualisation

```bash
# Installer les packages nécessaires
apt install -y \
    qemu-kvm \
    libvirt-daemon-system \
    libvirt-clients \
    virtinst \
    cpu-checker

# Vérifier avec kvm-ok
kvm-ok
# INFO: /dev/kvm exists
# KVM acceleration can be used

# Ajouter l'utilisateur au groupe kvm et libvirt
usermod -aG kvm,libvirt $USER

# Démarrer libvirtd
systemctl enable --now libvirtd
```

## Configuration Nova pour KVM

```yaml
# /etc/kolla/config/nova/nova-compute.conf
[libvirt]
virt_type = kvm
cpu_mode = host-passthrough  # Meilleures performances

# Si nested virtualization nécessaire pour les guests:
[libvirt]
cpu_mode = host-model
# OU pour nested explicite:
# cpu_mode = custom
# cpu_model = Skylake-Server-IBRS
```

## Flux de Décision Virtualisation

```mermaid
flowchart TD
    A[Vérifier support CPU] --> B{Flags vmx/svm ?}
    B -->|Non| C[❌ CPU incompatible<br>Vérifier BIOS/UEFI]
    B -->|Oui| D{/dev/kvm existe ?}

    D -->|Non| E[Charger modules KVM]
    D -->|Oui| F{Nested nécessaire ?}

    E --> F

    F -->|Non| G[✅ Prêt pour Nova<br>virt_type = kvm]
    F -->|Oui| H{Nested activé ?}

    H -->|Non| I[Activer nested]
    H -->|Oui| J[✅ Nested disponible]

    I --> J

    G --> K[Configurer Nova]
    J --> K
```

## Optimisations Performance

### Hugepages

```bash
# Vérifier la configuration actuelle
grep -i huge /proc/meminfo

# Configurer les hugepages (2MB pages)
# Réserver 16 GB = 8192 pages de 2MB
echo "vm.nr_hugepages = 8192" >> /etc/sysctl.d/99-hugepages.conf
sysctl -p /etc/sysctl.d/99-hugepages.conf

# Pour 1GB pages (plus efficace mais moins flexible)
# Nécessite paramètre kernel: hugepagesz=1G hugepages=16

# Configuration Nova pour utiliser les hugepages
# /etc/kolla/config/nova/nova-compute.conf
# [libvirt]
# cpu_mode = host-passthrough
```

### Vérifier IOMMU (pour passthrough PCI)

```bash
# Vérifier si IOMMU est activé
dmesg | grep -i iommu

# Activer dans GRUB si nécessaire
# /etc/default/grub
# GRUB_CMDLINE_LINUX="intel_iommu=on"  # Intel
# GRUB_CMDLINE_LINUX="amd_iommu=on"    # AMD

update-grub
# Reboot nécessaire
```

## Erreurs Courantes à Éviter

| Erreur | Conséquence | Solution |
|--------|-------------|----------|
| Virtualisation désactivée dans BIOS | "KVM not available" | Activer VT-x/AMD-V dans BIOS |
| Module KVM non chargé | Instances ne démarrent pas | `modprobe kvm_intel` ou `kvm_amd` |
| Permissions /dev/kvm | Erreur accès hyperviseur | Ajouter user au groupe kvm |
| cpu_mode incompatible | Live migration échoue | Utiliser host-model si cluster |
| Nested non activé | VMs dans VMs impossibles | Configurer nested=1 |
| Conflikt avec VirtualBox | KVM ne charge pas | Décharger vboxdrv d'abord |

## Diagnostic Avancé

```bash
# Script de diagnostic complet
#!/bin/bash

echo "=== Diagnostic Virtualisation ==="

# CPU
echo -e "\n[CPU]"
lscpu | grep -E "Model name|Virtualization|CPU\(s\):"

# Flags
echo -e "\n[Flags virtualisation]"
grep -o -E '(vmx|svm|ept|npt)' /proc/cpuinfo | sort -u

# KVM
echo -e "\n[Modules KVM]"
lsmod | grep kvm

# Nested
echo -e "\n[Nested]"
for f in /sys/module/kvm_*/parameters/nested; do
    [ -f "$f" ] && echo "$f: $(cat $f)"
done

# /dev/kvm
echo -e "\n[Device KVM]"
ls -la /dev/kvm 2>/dev/null || echo "Non trouvé"

# Libvirt
echo -e "\n[Libvirt]"
virsh version 2>/dev/null || echo "Non installé"

# kvm-ok
echo -e "\n[kvm-ok]"
kvm-ok 2>/dev/null || echo "cpu-checker non installé"
```

## Ressources

- [KVM Documentation](https://www.linux-kvm.org/page/Main_Page)
- [QEMU Documentation](https://www.qemu.org/docs/master/)
- [Libvirt Wiki](https://wiki.libvirt.org/)
- [OpenStack Nova Hypervisors](https://docs.openstack.org/nova/latest/admin/configuration/hypervisors.html)
- [Nested Virtualization](https://www.linux-kvm.org/page/Nested_Guests)

## Automatisation

### Script de vérification et activation KVM

```bash
#!/bin/bash
set -euo pipefail

echo "=== Vérification et activation de la virtualisation KVM ==="

# Vérifier le support CPU
echo ""
echo "[1/5] Vérification support CPU virtualisation..."
VIRT_FLAGS=$(grep -o -E '(vmx|svm)' /proc/cpuinfo | sort -u)
if [ -z "${VIRT_FLAGS}" ]; then
    echo "ERREUR: CPU ne supporte pas la virtualisation (pas de flags vmx/svm)"
    echo "Vérifier les paramètres BIOS/UEFI"
    exit 1
fi
echo "OK: Flags détectés: ${VIRT_FLAGS}"

# Détecter le type de CPU
if echo "${VIRT_FLAGS}" | grep -q vmx; then
    CPU_TYPE="intel"
    KVM_MODULE="kvm_intel"
elif echo "${VIRT_FLAGS}" | grep -q svm; then
    CPU_TYPE="amd"
    KVM_MODULE="kvm_amd"
fi
echo "Type CPU: ${CPU_TYPE}"

# Vérifier/Charger modules KVM
echo ""
echo "[2/5] Vérification modules KVM..."
if ! lsmod | grep -q "^kvm "; then
    echo "Chargement du module kvm..."
    modprobe kvm
fi

if ! lsmod | grep -q "^${KVM_MODULE} "; then
    echo "Chargement du module ${KVM_MODULE}..."
    modprobe "${KVM_MODULE}"
fi
echo "OK: Modules KVM chargés"

# Vérifier /dev/kvm
echo ""
echo "[3/5] Vérification /dev/kvm..."
if [ ! -e /dev/kvm ]; then
    echo "ERREUR: /dev/kvm n'existe pas"
    exit 1
fi
ls -la /dev/kvm
echo "OK: /dev/kvm accessible"

# Activer nested virtualization
echo ""
echo "[4/5] Configuration nested virtualization..."
NESTED_PARAM="/sys/module/${KVM_MODULE}/parameters/nested"
if [ -f "${NESTED_PARAM}" ]; then
    NESTED_STATUS=$(cat "${NESTED_PARAM}")
    echo "Statut actuel: ${NESTED_STATUS}"

    if [[ "${NESTED_STATUS}" =~ ^(N|0)$ ]]; then
        echo "Activation de nested virtualization..."

        # Configuration permanente
        echo "options ${KVM_MODULE} nested=1" > /etc/modprobe.d/kvm-nested.conf

        # Rechargement du module (attention: nécessite aucune VM active)
        if lsmod | grep -q "${KVM_MODULE}"; then
            echo "Déchargement ${KVM_MODULE}..."
            modprobe -r "${KVM_MODULE}" || {
                echo "ATTENTION: Impossible de décharger ${KVM_MODULE} (VMs actives?)"
                echo "Rebooter le serveur pour activer nested virtualization"
            }
        fi

        echo "Rechargement ${KVM_MODULE}..."
        modprobe "${KVM_MODULE}"

        NESTED_STATUS=$(cat "${NESTED_PARAM}")
        echo "Nouveau statut: ${NESTED_STATUS}"
    fi
    echo "OK: Nested virtualization activé"
else
    echo "ATTENTION: Paramètre nested non disponible pour ${KVM_MODULE}"
fi

# Installer outils de virtualisation
echo ""
echo "[5/5] Installation des outils de virtualisation..."
PACKAGES="qemu-kvm libvirt-daemon-system libvirt-clients virtinst cpu-checker"
for pkg in ${PACKAGES}; do
    if ! dpkg -l | grep -q "^ii  ${pkg} "; then
        echo "Installation de ${pkg}..."
        apt-get install -y "${pkg}"
    fi
done

# Activer libvirtd
systemctl enable --now libvirtd

# Vérification finale
echo ""
echo "=== Vérification finale ==="
if command -v kvm-ok &> /dev/null; then
    kvm-ok
fi

echo ""
echo "Configuration terminée!"
echo "Résumé:"
echo "  - CPU Type: ${CPU_TYPE}"
echo "  - KVM Module: ${KVM_MODULE}"
echo "  - Nested: $(cat ${NESTED_PARAM} 2>/dev/null || echo 'N/A')"
echo "  - /dev/kvm: $(ls -la /dev/kvm)"
```

> **PRA** : Ce script peut être exécuté pour vérifier le support KVM du serveur et activer automatiquement la nested virtualization. Idempotent et détecte automatiquement le type de processeur (Intel/AMD).

## Checkpoint

- [ ] Je sais vérifier les flags de virtualisation CPU (vmx/svm)
- [ ] Je comprends la différence entre KVM natif et nested virtualization
- [ ] J'ai vérifié que `/dev/kvm` existe et est accessible
- [ ] J'ai testé `kvm-ok` avec un résultat positif
- [ ] Je sais activer nested virtualization si nécessaire

---

**Prochaine étape** : [[openstack-learning/00-prerequis/00-05-docker-registry-local]]
