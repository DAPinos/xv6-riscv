Informe de instalación y ejecución de xv6 en VirtualBox
1. Procedimiento de instalación

La instalación de xv6 se realizó en un entorno Ubuntu ejecutado dentro de VirtualBox. En primer lugar, se actualizaron los paquetes del sistema y se instalaron las dependencias necesarias, entre ellas build-essential, gdb-multiarch y qemu-system-misc.

Posteriormente, se obtuvo el código fuente de xv6 mediante un fork del repositorio oficial en GitHub y su posterior clonación al entorno local utilizando el comando:

git clone https://github.com/DAPinos/xv6-riscv
cd xv6-riscv


Dado que el compilador RISC-V requerido no estaba disponible directamente en los repositorios estándar de Ubuntu, se procedió a instalar el toolchain oficial a través del proyecto riscv-gnu-toolchain, lo que permitió contar con riscv64-unknown-elf-gcc y binutils correctamente configurados.

Con los componentes listos, se compiló el proyecto utilizando:

make clean && make
make qemu

2. Problemas encontrados y soluciones aplicadas

Durante el proceso se identificaron distintos inconvenientes:

Ejecución en Windows:
En un primer intento dentro de Windows, la compilación mostraba mensajes completos pero el sistema operativo xv6 no llegaba a ejecutarse. El problema se resolvió al realizar un fork hacia una versión más reciente del repositorio en GitHub y continuar el proceso en Ubuntu sobre VirtualBox.

Paquetes no disponibles en Ubuntu:
El paquete gcc-riscv64-unknown-elf no pudo ser localizado en los repositorios de apt. La solución consistió en instalar el toolchain de RISC-V desde la fuente oficial.

Versión desactualizada de QEMU:
La compilación inicial arrojó el mensaje:

ERROR: Need qemu version >= 7.2


Esto evidenció que la versión incluida en los repositorios de Ubuntu era insuficiente. La solución fue actualizar QEMU a una versión más reciente (≥ 7.2), lo que permitió continuar con la ejecución.

Errores relacionados con mkfs:
Estos errores se presentaron de manera secundaria como consecuencia de la falta de QEMU actualizado. Una vez corregida la versión de QEMU, los errores desaparecieron y el proceso se completó con éxito.

3. Confirmación de funcionamiento

Tras la compilación y ejecución con QEMU actualizado, el sistema mostró en consola el arranque del kernel de xv6, indicando la inicialización de los harts y el inicio de sh. Posteriormente, al ejecutar el comando ls, se listaron los binarios incluidos, tales como cat, echo, ls, mkdir, entre otros.

Esto confirma que el kernel de xv6 quedó instalado y en funcionamiento correcto en el entorno configurado
