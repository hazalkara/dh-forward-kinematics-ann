# Reduction of Forward Kinematic Errors Arising from Nominal DH Parameters of a 6-Axis Robotic Arm Using Artificial Neural Networks

**Hazal Kara**, İdris Sancaktar · 18th International İstanbul Scientific Research Congress, Proceedings Book Vol. 3 (2025) · ISBN 978-9952-610-19-2 · [DOI](https://doi.org/10.30546/19023.978-9952-610-19-2.2025.5114)

Bu çalışmada, üretim sapmaları nedeniyle nominal Denavit-Hartenberg (DH) parametrelerinden kaynaklanan ileri kinematik konum hataları, UR5 robot kolu üzerinde veri temelli yöntemlerle azaltılmıştır. ROS 2 ortamında 20.000 eklem konfigürasyonu için nominal ve referans konumlar üretilmiş; Bagged Tree, SVR ve Ridge regresyonu ile yapay sinir ağı (YSA) karşılaştırılmıştır.

**Sonuç:** YSA, toplam (XYZ) konum hatasını **2,848 mm'den 0,159 mm'ye** indirerek **%94,41** iyileşme sağlamıştır (X: %93,01 · Y: %93,59 · Z: %97,84).

<p align="center">
  <img src="docs/rmse_karsilastirma.svg" width="75%" alt="Yöntemlere göre XYZ konum hatası">
</p>

İlgili çalışma: [Yüksek lisans tezi — YSA + Diferansiyel Evrim ile kinematik kalibrasyon](https://github.com/hazalkara/robot-kinematic-calibration)
