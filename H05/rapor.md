# Gazebo Simülasyon Raporu

## Başlatma komutu
cd ~/PX4-Autopilot
make px4_sitl gz_x500

## World örneği 
<world name="default">

World, simülasyonun tamamıdır.

## Model örneği 
<include>
  <pose degrees="true">-29 545 0.05 0 0 363</pose>
  <uri>model://runway</uri>
</include>

Burada pist modeli world'e eklendi.

## Pose örneği 
<pose degrees="true">-29 545 0.05 0 0 363</pose>

Pose, nesnenin konum ve yönüdür.
