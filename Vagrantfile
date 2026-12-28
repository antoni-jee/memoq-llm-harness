Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-22.04"
  config.vm.box_version = "202401.31.0"

  # Общие настройки для всех машин
  config.vm.provider "parallels"
  config.vm.synced_folder ".", "/vagrant", disabled: true

  # === MANAGER NODE ===
  config.vm.define "control-plane01" do |control_plane|
    control_plane.vm.hostname = "control-plane01"
    control_plane.vm.network "private_network", ip: "192.168.50.10"

    control_plane.vm.provider "parallels" do |prl|
      prl.name = "harness-control-plane01"
      prl.memory = 4096
      prl.cpus = 2
    end
  end

  # === WORKER 1 ===
  config.vm.define "worker01" do |worker|
    worker.vm.hostname = "worker01"
    worker.vm.network "private_network", ip: "192.168.50.11"
    
    worker.vm.provider "parallels" do |prl|
      prl.name = "harness-worker01"
      prl.memory = 6144
      prl.cpus = 2
    end  
  end

  # === WORKER 2 ===
  config.vm.define "worker02" do |worker|
    worker.vm.hostname = "worker02"
    worker.vm.network "private_network", ip: "192.168.50.12"
    
    worker.vm.provider "parallels" do |prl|
      prl.name = "harness-worker02"
      prl.memory = 6144
      prl.cpus = 2
    end
  end
end