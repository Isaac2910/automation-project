Vagrant.configure("2") do |config|
  config.vm.box_check_update = false

  config.vm.provider "vmware_desktop" do |v|
    v.gui = false
  end

  # 1. VM Ubuntu (Contrôleur Ansible + Serveur Web/DB)
  config.vm.define "ubuntu_node" do |ubuntu|
    ubuntu.vm.box = "generic/ubuntu2204"
    ubuntu.vm.network "private_network", ip: "192.168.142.10"
    
    ubuntu.vm.provider "vmware_desktop" do |v|
      v.memory = 1536
      v.cpus = 1
    end

    ubuntu.vm.provision "ansible_local" do |ansible|
      ansible.playbook = "site.yml"
      ansible.inventory_path = "inventory/hosts.ini"
      ansible.limit = "all"
      ansible.install = true
    end
  end

  # 2. VM Fedora (Serveur Web/DB) - Configuration SSH forcée
  config.vm.define "fedora_node" do |fedora|
    fedora.vm.box = "generic/fedora38"
    fedora.vm.network "private_network", ip: "192.168.142.11"
    
    # Paramètres de contournement du blocage SSH de Fedora
    fedora.ssh.password = "vagrant"
    fedora.ssh.insert_key = false
    fedora.ssh.keys_only = false
    
    fedora.vm.provider "vmware_desktop" do |v|
      v.memory = 1024
    end
  end


  # 3. VM Windows Server (Version "Core" Ultra-Légère pour VMware)
  config.vm.define "windows_node" do |win|
    win.vm.box = "gusztavvargadr/windows-server-2022-standard-core"
    win.vm.network "private_network", ip: "192.168.142.12"
    win.vm.communicator = "winrm"
    win.vm.provider "vmware_desktop" do |v|
      v.memory = 2048
      v.cpus = 2
    end
  end


end
