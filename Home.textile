**** Cloud Builder preparation **** 

echo "bringup.mgmt.cluster.minimum.size=1" >> /etc/vmware/vcf/bringup/application.properties
systemctl restart vcf-bringup.service
umount /mnt/iso
mkdir -p /overlay/{upper,work}
mkdir -p /root/oldiso
mount -o loop /opt/vmware/vcf/iso/sddc-foundation-bundle.iso /root/oldiso
modprobe overlay
mount -t overlay -o lowerdir=/root/oldiso,upperdir=/overlay/upper,workdir=/overlay/work overlay /mnt/iso
ORIGINAL_NSX_OVA_PATH=$(find /mnt/iso -print | grep nsx-unified)
ORIGINAL_NSX_OVA_BASEPATH=$(dirname ${ORIGINAL_NSX_OVA_PATH})
ORIGINAL_NSX_OVA_FILENAME=$(basename ${ORIGINAL_NSX_OVA_PATH})
ORIGINAL_NSX_OVF_FILENAME="${ORIGINAL_NSX_OVA_FILENAME%.*}.ovf"
NEW_NSX_OVA_PATH=$(echo ${ORIGINAL_NSX_OVA_PATH} | sed 's#/mnt/iso/#/overlay/work/work/#g')
NEW_NSX_OVA_BASEPATH=$(dirname ${NEW_NSX_OVA_PATH})
NEW_NSX_OVF_PATH="${NEW_NSX_OVA_BASEPATH}/${ORIGINAL_NSX_OVF_FILENAME}"
NEW_NSX_OVA_PATH="${NEW_NSX_OVA_BASEPATH}/${ORIGINAL_NSX_OVA_FILENAME}"
mkdir -p ${NEW_NSX_OVA_BASEPATH}
ovftool --acceptAllEulas --allowExtraConfig --allowAllExtraConfig --disableVerification ${ORIGINAL_NSX_OVA_PATH} ${NEW_NSX_OVF_PATH}
rm ${NEW_NSX_OVA_BASEPATH}/*.mf
sed -i '/        <rasd:Reservation>.*/d' ${NEW_NSX_OVF_PATH}
ovftool --acceptAllEulas --allowExtraConfig --allowAllExtraConfig --disableVerification ${NEW_NSX_OVF_PATH} ${NEW_NSX_OVA_PATH}
rm ${NEW_NSX_OVA_BASEPATH}/*.ovf
rm ${NEW_NSX_OVA_BASEPATH}/*.vmdk
chown nobody:nogroup -R /overlay/work
chmod -R 755 /overlay/work
chown nobody:nogroup -R /mnt/iso
chmod -R 755 /mnt/iso

-----------------------------------------------------------------------------------------------------------------------
