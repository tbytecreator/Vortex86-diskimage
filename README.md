# Vortex86-diskimage

Uma imagem de DOS 6.22 para o Vortex86sx
Para testar a imagem em uma máquina virtual, instale o QEMU:

'''bash
sudo apt update
sudo apt install -y qemu-system-x86 qemu-utils ovmf
'''

## Para gravar a imagem em um cartão compact Flash 32MB (troque sdX pelo nome do dispositivo do seu cartão CF)

1. Verifique o identificador do cartão:
'''bash
lsblk
'''

2. Grave a imagem no cartão usando dd (ou ferramentas gráficas como Balena Etcher):
'''bash
sudo dd if=dos622.img of=/dev/sdX bs=4M status=progress
sync
'''

## Para testar a imagem (troque sdX pelo nome do dispositivo do seu cartão CF)

1. Verifique o nome do dispositivo (ex: /dev/sdb ou /dev/sdc):
'''bash
lsblk
'''

2. Desmonte qualquer partição listada nele (ex: sdX1):
'''bash
sudo umount /dev/sdX*
'''

3. Inicie a máquina virtual apontando para o seu cartão CF
'''bash
sudo qemu-system-i386 -drive file=/dev/sdX,format=raw,index=0,media=disk -boot c
'''
