# Movesense Development Enviroment 

#### 1. Download & install Vagrant 

#### 2. Download & Start VirtualBox

#### 2. Vagrant file configuration 

Goto new empty directory, write `vagrant init ubuntu/bionic64`. That generates a Vagrantfile. copy paste the contents inside movesenses own Vagrant file you can see in it's repository. Do not include config.vm.box = 'ubuntu/amd64'. It needs to remain as config.vm.box = 'ubuntu/bionic64'. So copy paste everything except that part.

#### 3. Run vagrant on virtual-box

Type `vagrant up`, that will pull an ubuntu virtual machine, which you can also see in the VM application. But do not access it

#### 4. Enter the Vagrant-shell

Type `vagrant ssh`, you will be in the shell of the Ubuntu you pulled.

#### 5. No files should be missing...

Because of the tools specified in the Vagrant file, you shouldn't need to bother installing all the tools needed manually. But if there's certain stuff missing, see movesense's #README file and download all the tools needed (CMake, Ninja etc).

#### 6. Clone the repository and change version to 1.8.1

The latest version is bugged so we use an older one. 

`git init `

`git clone https://bitbucket.org/suunto/movesense-device-lib.git `

`cd  movesense-device-lib`

`git tag -l`

`git checkout release_1.8.1`


#### 7. Build the program

`cd movesense-device-lib`

`mkdir myBuild`

`cd myBuild`

`cmake -G Ninja -DMOVESENSE_CORE_LIBRARY=../MovesenseCoreLib/ -DCMAKE_TOOLCHAIN_FILE=../MovesenseCoreLib/toolchain/gcc-nrf52.cmake -DCMAKE_BUILD_TYPE=Release ../samples/blinky_app/`

`ninja dfupkg`

You should get a hex file in a zip

#### 8. Exit the shell 

You can exit the shell using the `exit` command.

# OVA Update 

1. Download the android app "Movesense DFU" or get their Showcase app from bitbucket. 
2. Select the zip file you compiled and pair up with the device and press proceed. 