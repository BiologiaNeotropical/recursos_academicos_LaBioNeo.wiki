# ¿Cómo instalar una máquina virtual de windows en Ubuntu?

## KVM + QEMU + virtual machine manager

Una máquina virtual permite correr diferentes sistemas operativos desde el mismo hardware. En los siguientes videos ([video1](https://www.youtube.com/watch?v=WmFpwpW6Xko&ab_channel=MyLinuxForWork), [video2](https://www.youtube.com/watch?v=XX_F_pnT3eM&ab_channel=TecGeminis)) se muestran las instrucciones de como crear una con el sistema operativo de Windows en una máquina que corre con Ubuntu.

### Pasos

1. Instalar virtual machine manager en linux 

```
sudo apt install virt-manager
sudo systemctl enable --now libvirtd
reboot
```

2. Descargar la imagen de [windows 11](https://www.microsoft.com/software-download/windows11).

3. Descargar un paquete de drivers ([Latest virtio-win ISO](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/latest-virtio/virtio-win.iso)) para windows (permite, más tarde añadir diferentes resoluciones de pantalla, entre otras cosas).

4. Crear nueva máquina virtual. 

5. Configurar la máquina virtual (ver el video)
> Notas importantes: 
> * En la sección de boot options hay que poner hasta arriba la de CDROOM. Además hay que asegurarse de que en el disco de CDRoom está direccionado a la imagen del sistema operativo que queremos instalar. 
> * Hay que añadir el paquete de drivers como hardware extra 

6. Instalar y configurar el software dentro de la máquina virtual (windows 11)

7. Se puede añadir office 365 con la cuenta de la unam ([guia](https://guiaunam.org/unam-office/)) 

8. Instalar [spice-space](https://www.spice-space.org/download.html), específicamente en la sección de binarios de Windows el que se llama spice-guest-tools (drivers para una mejor integración entre linux y windows). 

> Nota: A mi no me funcionó la opción de ajustar la resolución de acuerdo con el tamaño de la pantalla. Sin embargo, se puede ajustar la resolución desde windows para que se vea bien en la pantalla completa.

