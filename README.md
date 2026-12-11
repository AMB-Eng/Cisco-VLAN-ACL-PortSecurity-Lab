# Cisco-VLAN-ACL-PortSecurity-Lab
Enterprise Network Segmentation & Multi-Layer Security Lab (Cisco Packet Tracer)
تصميم وتأمين شبكة مؤسسية متعددة الطبقات باستخدام Cisco Packet Tracer
Author / إعداد: Abdulrahman Majed Al-Badani (عبدالرحمن ماجد البعداني)
Email / البريد الإلكتروني: abdulrahman.m.albadani@gmail.com
English Documentation
1. Project Overview
This lab demonstrates the design, implementation, and hardening of a segmented enterprise network built on Cisco IOS (Router-1 & Switch-1). Following a Defense-in-Depth approach, the topology isolates organizational departments using VLANs and VLSM, enforces least-privilege traffic filtering via Extended ACLs, locks down Layer 2 access ports using Port Security, and secures administrative access with SSHv2 and encrypted credentials.
2. Network Architecture & VLSM Addressing Plan
The network utilizes a Router-on-a-Stick topology connected via an IEEE 802.1Q Trunk (GigabitEthernet0/1 on Switch-1 to GigabitEthernet0/0 on Router-1), restricted strictly to active VLANs (2-4). Subnets were allocated in descending order using VLSM to prevent overlapping and minimize IP waste:
 * Employee Department (VLAN 3):
   * Network Address: 192.168.1.0 | Subnet Mask: 255.255.255.240 (/28)
   * Default Gateway: 192.168.1.1
   * Allocation: DHCP Pool Employee (.1 excluded)
   * Switch Ports: Fa0/6 – Fa0/19
 * Manager Department (VLAN 2):
   * Network Address: 192.168.1.16 | Subnet Mask: 255.255.255.248 (/29)
   * Default Gateway: 192.168.1.17
   * Allocation: DHCP Pool Manager (.17 and .22 excluded)
   * Switch Ports: Fa0/1 – Fa0/5
 * Server Segment (VLAN 4):
   * Network Address: 192.168.1.24 | Subnet Mask: 255.255.255.252 (/30)
   * Default Gateway: 192.168.1.25
   * Allocation: Static IP 192.168.1.26 / DHCP Pool Server
   * Switch Port: Fa0/20
 * Switch Management SVI (VLAN 2):
   * Management IP: 192.168.1.22 | Subnet Mask: 255.255.255.248 (/29)
   * Default Gateway: 192.168.1.17 (Interface Vlan2)
3. Implemented Security & Hardening Controls
 * Layer 3 Traffic Filtering (Extended ACL):
   * Configured an Extended Named ACL (Block_S_From_E) applied inbound on the Employee sub-interface (GigabitEthernet0/0.3)—closest to the traffic source (deny ip 192.168.1.0 0.0.0.15 192.168.1.24 0.0.0.3, followed by permit ip any any).
   * Result: Blocks all Employee hosts from accessing the Server subnet while allowing Employee-to-Manager communication and full Manager-to-Server access.
 * Layer 2 Access Control (Port Security & Port Hardening):
   * Sticky MAC Learning (Fa0/1 – Fa0/19): Enabled switchport port-security with mac-address sticky to dynamically bind legitimate workstation MAC addresses (0001.963A.37CC, 0001.C933.A5D8, etc.).
   * Static MAC Binding (Fa0/20): Hardcoded the Server's MAC address (0090.2B56.96E9) for strict identity enforcement.
   * Non-Disruptive Violation Mode (restrict): Configured violation restrict across access ports so unauthorized MAC frames are silently dropped and logged without placing the interface into an err-disabled state.
   * Unused Port Lockdown: Administratively shut down all unused switch ports (Fa0/2–Fa0/5, Fa0/8–Fa0/19, Fa0/21–Fa0/24, Gi0/2, and Vlan1) to reduce unauthorized physical plug-ins.
   * Trunk Pruning: Restricted GigabitEthernet0/1 to carry only required VLANs (switchport trunk allowed vlan 2-4).
 * Device Hardening & Encrypted Management (SSHv2):
   * Credential Encryption: Enabled service password-encryption alongside salted MD5 (secret 5) hashes for privileged EXEC (enable secret) and local user accounts (username admin).
   * Secure Remote Access: Configured SSH version 2 (ip ssh version 2) on both Router-1 and Switch-1, enforced transport input ssh and login local on Router-1 VTY lines with a 5-minute idle timeout (exec-timeout 5 0), and assigned Switch-1 a management SVI (192.168.1.22 in VLAN 2).
   * Console & Legal Notice: Protected Console lines (line con 0) with password authentication and logging synchronous, and configured a legal warning banner motd on Router-1.
4. Verification Commands
 * show ip interface brief & show vlan brief — Verified active sub-interfaces, SVI Vlan2, and accurate VLAN-to-port assignments.
 * show ip access-lists — Confirmed hit counters (matches) incrementing on deny ip 192.168.1.0 0.0.0.15 192.168.1.24 0.0.0.3 during unauthorized ping attempts.
 * show port-security — Validated sticky/static MAC bindings and restrict mode enforcement.
 * show ip ssh — Verified active SSHv2 daemon on network devices.
التوثيق باللغة العربية
1. نظرة عامة على المشروع
يوضح هذا المختبر العملي تصميم وتنفيذ وتحصين شبكة مؤسسية مقسمة باستخدام Cisco IOS على جهازي Router-1 و Switch-1. ووفق منهجية الدفاع متعدد الطبقات (Defense-in-Depth)، تفصل البنية بين أقسام المؤسسة باستخدام VLANs و VLSM، وتفرض سياسة أقل الصلاحيات عبر قوائم التحكم الممتدة (Extended ACLs)، وتؤمّن منافذ الوصول في الطبقة الثانية عبر Port Security، وتحمي الإدارة عن بُعد عبر SSHv2 وتشفير كلمات المرور.
2. البنية التحتية وخطة تقسيم العناوين (VLSM Addressing Plan)
تعتمد الشبكة على بنية Router-on-a-Stick عبر وصلة IEEE 802.1Q Trunk بين منفذ GigabitEthernet0/1 في السويتش ومنفذ GigabitEthernet0/0 في الراوتر، مع حصر مرور البيانات على الشبكات النشطة فقط (VLAN 2-4). تم توزيع الشبكات تنازلياً باستخدام VLSM لمنع تداخل العناوين وتقليل الهدر:
 * قسم الموظفين (VLAN 3):
   * عنوان الشبكة: 192.168.1.0 | قناع الشبكة: 255.255.255.240 (/28)
   * البوابة الافتراضية: 192.168.1.1
   * التوزيع: نطاق DHCP باسم Employee (مع استثناء .1)
   * منافذ السويتش: Fa0/6 – Fa0/19
 * قسم الإدارة (VLAN 2):
   * عنوان الشبكة: 192.168.1.16 | قناع الشبكة: 255.255.255.248 (/29)
   * البوابة الافتراضية: 192.168.1.17
   * التوزيع: نطاق DHCP باسم Manager (مع استثناء .17 و .22)
   * منافذ السويتش: Fa0/1 – Fa0/5
 * قسم السيرفر (VLAN 4):
   * عنوان الشبكة: 192.168.1.24 | قناع الشبكة: 255.255.255.252 (/30)
   * البوابة الافتراضية: 192.168.1.25
   * التوزيع: عنوان ثابت 192.168.1.26 / نطاق DHCP باسم Server
   * منفذ السويتش: Fa0/20
 * واجهة إدارة السويتش (SVI - VLAN 2):
   * عنوان الإدارة: 192.168.1.22 | قناع الشبكة: 255.255.255.248 (/29)
   * البوابة الافتراضية: 192.168.1.17 (Interface Vlan2)
3. الإجراءات الأمنية والتقنية المطبقة
 * فلترة حركة البيانات في الطبقة الثالثة (Extended ACL):
   * إنشاء قائمة تحكم ممتدة باسم Block_S_From_E وتطبيقها في اتجاه الدخول (Inbound) على واجهة الموظفين الفرعية (GigabitEthernet0/0.3) باعتبارها أقرب نقطة لمصدر الحركة (deny ip 192.168.1.0 0.0.0.15 192.168.1.24 0.0.0.3 ثم permit ip any any).
   * النتيجة: منع جميع أجهزة الموظفين من الوصول إلى شبكة السيرفر، مع السماح بتواصلهم مع قسم الإدارة وإبقاء صلاحية الإدارة الكاملة للوصول إلى السيرفر.
 * حماية الطبقة الثانية وتحصين المنافذ (Port Security & Port Hardening):
   * التعلم التلقائي المرن (Sticky MAC) على Fa0/1 – Fa0/19: تفعيل switchport port-security مع خاصية mac-address sticky لربط المنافذ تلقائياً بعناوين MAC للأجهزة المصرح بها (0001.963A.37CC، 0001.C933.A5D8).
   * التثبيت اليدوي الصارم (Static MAC) على Fa0/20: ربط منفذ السيرفر بعنوانه الفيزيائي الحقيقي (0090.2B56.96E9) للحد من انتحال الهوية.
   * سياسة المخالفة غير المعطِّلة (restrict): ضبط violation restrict لرفض حزم أي جهاز دخيل في صمت وتسجيل المحاولة دون إطفاء المنفذ (err-disabled) أو تعطيل استمرارية العمل عند إعادة الجهاز الأصلي.
   * إغلاق المنافذ غير المستخدمة: تعطيل جميع المنافذ الفارغة إدارياً (shutdown) على Fa0/2–Fa0/5، وFa0/8–Fa0/19، وFa0/21–Fa0/24، وGi0/2، وVlan1 للحد من التوصيل الفيزيائي غير المصرح به.
   * تقييد وصلة الـ Trunk: حصر مرور الشبكات على GigabitEthernet0/1 في الشبكات المطلوبة فقط (switchport trunk allowed vlan 2-4).
 * تحصين الأجهزة والإدارة المشفرة (Device Hardening & SSHv2):
   * تشفير بيانات الاعتماد: تفعيل service password-encryption واستخدام خوارزمية التشفير (secret 5) لكلمة مرور وضع الامتياز (enable secret) وحساب المسؤول المحلي (username admin).
   * الإدارة الآمنة عن بُعد (SSHv2): تفعيل النسخة الثانية من بروتوكول SSH على Router-1 و Switch-1، وحصر الدخول عن بُعد على الراوتر ببروتوكول SSH والمصادقة المحلية (transport input ssh و login local) مع مهلة خمول 5 دقائق (exec-timeout 5 0)، وتخصيص عنوان إدارة للسويتش (192.168.1.22 ضمن VLAN 2).
   * حماية الكونسول ورسالة التحذير: تأمين منافذ line con 0 بكلمة مرور ومزامنة السجلات (logging synchronous)، وإضافة رسالة تحذير قانونية (banner motd) على الراوتر.
4. أوامر التحقق والاختبار (Verification)
 * show ip interface brief و show vlan brief — التأكد من نشاط الواجهات الفرعية وواجهة إدارة السويتش Vlan2 وتطابق توزيع المنافذ.
 * show ip access-lists — التحقق من ارتفاع عداد التطابقات (matches) عند محاولة وصول الموظفين للسيرفر.
 * show port-security — مراجعة عناوين MAC المثبتة والتحقق من عمل وضع restrict.
 * show ip ssh — التأكد من تفعيل خادم SSHv2 بنجاح.
Contact / للتواصل:
Abdulrahman Majed Al-Badani | عبدالرحمن ماجد البعداني
Email: abdulrahman.m.albadani@gmail.com

