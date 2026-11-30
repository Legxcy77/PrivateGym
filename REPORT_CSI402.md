# รายงานโครงงานวิชา CSI402
## ระบบบริหารจัดการฟิตเนสส่วนตัว (PrivateGym — Luxury Private Fitness & Pod Booking Platform)

**จัดทำโดย**
นาย ปวริศ ธรรมวงษ์ รหัสนักศึกษา 67096366

**เสนอ**
อาจารย์ ณัฐพล พุทธจรรยาวงศ์

รายงานฉบับนี้เป็นส่วนหนึ่งของการศึกษา
วิชา CSI402 การเชื่อมต่อโปรแกรมส่วนหน้ากับโปรแกรมส่วนหลัง
ภาคเรียนที่ 2 ปีการศึกษา 2568
คณะเทคโนโลยีสารสนเทศ มหาวิทยาลัยศรีปทุม

---

## ส่วนที่ 1: Requirement Specification (ความต้องการของระบบ)
*(อ้างอิงเอกสาร Requirement จากลูกค้า: นายนิรินทร์ เทพวิสุทธิพันธุ์ 67132694)*

### 1. ข้อมูลทั่วไปและภาพรวมของระบบ
- **ชื่อระบบ:** PrivateGym
- **ประเภทระบบ:** เว็บไซต์สำหรับสมัครสมาชิกและจัดการบริการฟิตเนส/ยิม
- **วัตถุประสงค์:**
  - ให้ลูกค้าสามารถสมัครสมาชิก ดูแพ็กเกจและโปรโมชั่น ซื้อบริการ ชำระเงิน จองเวลาเข้าใช้บริการ ตรวจสอบสิทธิ์ และติดตามประวัติการใช้บริการผ่านเว็บไซต์ได้
  - พนักงานสามารถจัดการสมาชิก การจอง และการเช็กอิน ผู้ฝึกสอนสามารถจัดการตารางการฝึกและข้อมูลการฝึกของลูกค้า และผู้ดูแลระบบสามารถจัดการข้อมูลทั้งหมดของระบบ รวมถึงตรวจสอบรายงานและสถิติการใช้บริการ
  - พัฒนาด้วย **ASP.NET Core 10 MVC**, **Entity Framework Core** และเชื่อมต่อฐานข้อมูล **MySQL (`CSI402DB`)** บน Localhost พร้อมระบบควบคุมสิทธิ์ตามบทบาท (Role-Based Access Control)

### 2. บทบาทผู้ใช้และสิทธิ์การใช้งาน (Actor ของระบบ)
1. **Customer / Member (ลูกค้า / สมาชิก):** สมัครสมาชิก, ซื้อแพ็กเกจ, ใช้โปรโมชั่น, ชำระเงิน, จองเวลาเข้าใช้บริการ (Private Pod) และจอง Trainer, ตรวจสอบโควตาคงเหลือ, วันหมดอายุ และประวัติการใช้บริการ/การฝึก/การชำระเงิน
2. **Staff (พนักงาน):** ตรวจสอบข้อมูลสมาชิก, รายการจอง, แพ็กเกจและจำนวนครั้งคงเหลือ, บันทึกการเช็กอิน-เช็คเอาท์ และจัดการสถานะห้อง Pod
3. **Trainer (ผู้ฝึกสอน):** จัดการตารางการสอนและเวลาว่างของตนเอง, ตรวจสอบรายการจองและข้อมูลพื้นฐานของลูกค้า, ยืนยันการให้บริการ และบันทึกผลการฝึก
4. **Accountant (ฝ่ายบัญชีและการเงิน):** ตรวจสอบรายการชำระเงิน, ออกใบกำกับภาษี และตรวจสอบสัญญาแพ็กเกจสมาชิก
5. **Admin (ผู้ดูแลระบบ):** จัดการข้อมูลทั้งหมดของระบบ (สมาชิก, พนักงาน, Trainer, แพ็กเกจ, โปรโมชั่น, การชำระเงิน, การจอง, ตารางเวลา, สิทธิ์ผู้ใช้งาน) และตรวจสอบ Dashboard สถิติ/รายงานสรุป

### 3. ขอบเขตและฟังก์ชันหลักของระบบ
- **3.1** ระบบสมัครสมาชิก (Register) และเข้าสู่ระบบ (Login) พร้อมกำหนดสิทธิ์ตาม Role (`SessionAuthorizeAttribute`)
- **3.2** ระบบแพ็กเกจและโปรโมชั่น (แสดงแพ็กเกจ, ราคา, จำนวนครั้ง, ระยะเวลา และโปรโมชั่นสำหรับลูกค้าใหม่/สมาชิก)
- **3.3** ระบบซื้อแพ็กเกจและชำระเงิน (เลือกแพ็กเกจ, คำนวณยอดชำระ, บันทึกการชำระเงินและประวัติ)
- **3.4** ระบบจองวันและเวลาเข้าใช้บริการ (Private Pod) และระบบจอง Trainer (ป้องกันการจองซ้อนในช่วงเวลาเดียวกัน)
- **3.5** ระบบเช็กอินเข้าใช้บริการและตรวจสอบสิทธิ์/จำนวนครั้งคงเหลือ
- **3.6** ระบบประวัติการใช้บริการ การจอง การฝึก และการชำระเงิน
- **3.7** ระบบจัดการและรายงานสถิติสำหรับ Admin / Accountant (รายวัน/รายเดือน/รายปี)
- **3.8** การออกแบบธีม **Dark / Active / Modern** เน้นความเรียบง่าย ใช้งานได้ทั้ง Desktop และ Mobile

---

## ส่วนที่ 2: Flowchart (ผังงานการทำงานของระบบ)

### 2.1 ผังงานภาพรวมระบบ (System Overview Flowchart)

```mermaid
flowchart TD
    Start([Start]) --> Home["เข้าเว็บไซต์หน้าแรก (Home)"]
    Home --> IsLogin{"เข้าสู่ระบบแล้ว?"}
    IsLogin -- "ยังไม่เข้าสู่ระบบ" --> Public["ดูหน้าแรก / แพ็กเกจ / ห้อง Pod / โค้ช / ติดต่อ"]
    Public --> ActionChoice{"เลือกทำรายการ"}
    ActionChoice -- "สมัครสมาชิก" --> Reg["หน้า Register กรอกข้อมูล + เลือกแพ็กเกจ"]
    Reg --> Login["หน้า Login กรอก Email / Password"]
    ActionChoice -- "เข้าสู่ระบบ" --> Login
    IsLogin -- "เข้าสู่ระบบแล้ว" --> CheckRole{"ตรวจสอบ Role"}
    Login --> CheckRole

    CheckRole -- "Member" --> Cust["Customer Portal (/Customer)"]
    CheckRole -- "Staff" --> Staff["Staff Portal (/Staff)"]
    CheckRole -- "Trainer" --> Trainer["Trainer Portal (/Trainer)"]
    CheckRole -- "Accountant" --> Acc["Accountant Portal (/Accountant)"]
    CheckRole -- "Admin" --> Admin["Admin Portal (/Admin)"]

    Cust --> Stop([Stop])
    Staff --> Stop
    Trainer --> Stop
    Acc --> Stop
    Admin --> Stop
```

### 2.2 ผังงานกระบวนการเข้าสู่ระบบ (Login) และสมัครสมาชิก (Register)

```mermaid
flowchart TD
    Start([Start]) --> Choice{"Login หรือ Register?"}
    Choice -- "Register" --> RegForm["กรอก FullName, Email, Phone, Password, Branch, Package"]
    RegForm --> RegValid{"ข้อมูลครบและ Email/Phone ไม่ซ้ำ?"}
    RegValid -- "ไม่ผ่าน" --> RegErr["แสดง Error กลับหน้า Register"] --> RegForm
    RegValid -- "ผ่าน" --> SaveUser["Hash Password + บันทึก Users, MemberSubscriptions, Payments"]
    SaveUser --> LoginForm

    Choice -- "Login" --> LoginForm["กรอก Email/Phone และ Password"]
    LoginForm --> AuthCheck{"ตรวจสอบรหัสผ่านและ Status != Inactive?"}
    AuthCheck -- "ไม่ผ่าน" --> LoginErr["แสดง Error กลับหน้า Login"] --> LoginForm
    AuthCheck -- "ผ่าน" --> SetSession["บันทึก UserId, RoleId, RoleName, UserEmail ลง Session"]
    SetSession --> RedirectRole["Redirect ตาม RoleName (Admin/Staff/Trainer/Accountant/Customer)"]
    RedirectRole --> End([End])
```

### 2.3 ผังงานกระบวนการจองห้องซ้อมและเทรนเนอร์ (Customer BookSession)

```mermaid
flowchart TD
    Start([Start]) --> SelectBranch["เลือกสาขา (ทองหล่อ / อารีย์ / สุขุมวิท 39)"]
    SelectBranch --> SelectPod["เลือกห้อง Pod และวันที่ต้องการจอง"]
    SelectPod --> LoadSlots["โหลดรอบเวลาจาก DB (เช็คเวลาปัจจุบัน UTC+7, คิวจอง, รอบปิดปรับปรุง)"]
    LoadSlots --> PickSlot["เลือกรอบเวลาที่ว่าง + เลือก Trainer (ถ้ามี)"]
    PickSlot --> CheckQuota{"โควตา Pod / PT คงเหลือพอ?"}
    CheckQuota -- "ไม่พอ" --> ErrQuota["แจ้งเตือนโควตาไม่พอ"] --> Stop([End])
    CheckQuota -- "พอ" --> SaveBooking["บันทึก Bookings (Confirmed) + ตัดโควตา MemberSubscriptions"]
    SaveBooking --> MyBookings["แสดงใน MyBookings พร้อม QR Check-in"] --> Stop
```

---

## ส่วนที่ 3: Data Flow Diagram (DFD)

### 3.1 DFD ภาพรวมระบบ (Context Diagram / Level 0)

```mermaid
flowchart LR
    Guest["Guest (ผู้เยี่ยมชม)"] -- "ข้อมูลสมัครสมาชิก / จองทดลองเล่น" --> Sys(("ระบบบริหารจัดการฟิตเนส\nPrivateGym"))
    Sys -- "ข้อมูลแพ็กเกจ / ห้อง Pod / โค้ช / สาขา" --> Guest

    Member["Member (สมาชิก)"] -- "ข้อมูล Login / จอง Pod & PT / แก้ไขโปรไฟล์" --> Sys
    Sys -- "โควตาคงเหลือ / ตารางจอง / QR Check-in" --> Member

    Staff["Staff (พนักงานสาขา)"] -- "เช็คอิน-เช็คเอาท์ / ล็อกรอบ Pod" --> Sys
    Sys -- "คิวจองวันนี้ / ตาราง Master Schedule" --> Staff

    Trainer["Trainer (โค้ช)"] -- "บันทึกผลฝึก / ตารางว่าง" --> Sys
    Sys -- "คิวสอน / ข้อมูลลูกเทรน" --> Trainer

    Accountant["Accountant (บัญชี)"] -- "ตรวจสอบบิล / ออกใบกำกับภาษี" --> Sys
    Sys -- "รายงานรายได้ / ประวัติชำระเงิน" --> Accountant

    Admin["Admin (ผู้ดูแลระบบ)"] -- "จัดการ Users / Roles / Branches / Packages / Pods" --> Sys
    Sys -- "Dashboard ภาพรวม / รายงานทั้งหมด" --> Admin
```

### 3.2 DFD รายละเอียด (Level 1)
1. **Process 1.0 Authentication & Registration:** รับข้อมูลจาก `Guest` ตรวจสอบกับ `D1: Users` และ `D2: Roles` พร้อมสร้างสัญญาใน `D5: MemberSubscriptions` และบิลใน `D9: Payments`
2. **Process 2.0 Pod & Trainer Booking:** รับคำขอจองจาก `Member` ตรวจสอบห้องว่างจาก `D6: Pods`, `D7: Trainers`, `D8: Bookings` และตัดโควตาใน `D5: MemberSubscriptions`
3. **Process 3.0 Branch Operations & Check-in:** `Staff` ดึงคิวจองจาก `D8: Bookings` และบันทึกเวลาเข้า-ออกลง `D10: CheckIns`
4. **Process 4.0 Finance & Admin Management:** `Accountant` และ `Admin` ดึงข้อมูลจากทุกตารางเพื่อสรุปรายได้ ตรวจสอบการชำระเงิน และจัดการข้อมูลหลักของระบบ

---

## ส่วนที่ 4: Data Dictionary (พจนานุกรมข้อมูล)

ระบบ PrivateGym ใช้ฐานข้อมูลเชิงสัมพันธ์ **MySQL (`CSI402DB`)** ประกอบด้วยตารางหลัก **10 ตาราง** ดังนี้:

### 1. ตาราง `Roles` (บทบาทและสิทธิ์การใช้งาน)
| ชื่อ Field | ชนิดข้อมูล | Null | Key | คำอธิบาย |
| :--- | :--- | :--- | :--- | :--- |
| `RoleId` | INT | NOT NULL | PK | รหัสบทบาท (Auto Increment) |
| `RoleName` | VARCHAR(50) | NOT NULL | UNIQUE | ชื่อบทบาท (`Admin`, `Member`, `Staff`, `Trainer`, `Accountant`) |
| `Description` | VARCHAR(255) | NULL | - | คำอธิบายสิทธิ์การใช้งาน |

### 2. ตาราง `Branches` (สาขาฟิตเนส)
| ชื่อ Field | ชนิดข้อมูล | Null | Key | คำอธิบาย |
| :--- | :--- | :--- | :--- | :--- |
| `BranchId` | INT | NOT NULL | PK | รหัสสาขา (Auto Increment) |
| `BranchName` | VARCHAR(100) | NOT NULL | - | ชื่อสาขา (เช่น สาขาทองหล่อ, สาขาอารีย์, สาขาสุขุมวิท 39) |
| `Location` | VARCHAR(255) | NOT NULL | - | ที่ตั้งสาขา |
| `Phone` | VARCHAR(20) | NULL | - | เบอร์โทรศัพท์สาขา |
| `CreatedAt` | DATETIME | NULL | - | วันเวลาที่สร้างข้อมูล |

### 3. ตาราง `Users` (ผู้ใช้งานระบบ)
| ชื่อ Field | ชนิดข้อมูล | Null | Key | คำอธิบาย |
| :--- | :--- | :--- | :--- | :--- |
| `UserId` | INT | NOT NULL | PK | รหัสผู้ใช้งาน (Auto Increment) |
| `FullName` | VARCHAR(100) | NOT NULL | - | ชื่อ-นามสกุล |
| `Email` | VARCHAR(100) | NOT NULL | UNIQUE | อีเมลสำหรับเข้าสู่ระบบ |
| `Phone` | VARCHAR(20) | NOT NULL | - | หมายเลขโทรศัพท์ |
| `PasswordHash` | VARCHAR(255) | NOT NULL | - | รหัสผ่านที่เข้ารหัสแล้ว |
| `RoleId` | INT | NOT NULL | FK | อ้างอิง `Roles.RoleId` |
| `HomeBranchId` | INT | NULL | FK | อ้างอิง `Branches.BranchId` (สาขาหลัก) |
| `Status` | VARCHAR(20) | NULL | - | สถานะบัญชี (`Active`, `Inactive`, `Suspended`) |
| `CreatedAt` | DATETIME | NULL | - | วันเวลาที่สมัคร |

### 4. ตาราง `Packages` (แพ็กเกจสมาชิก)
| ชื่อ Field | ชนิดข้อมูล | Null | Key | คำอธิบาย |
| :--- | :--- | :--- | :--- | :--- |
| `PackageId` | INT | NOT NULL | PK | รหัสแพ็กเกจ |
| `PackageName` | VARCHAR(100) | NOT NULL | - | ชื่อแพ็กเกจ (เช่น Starter Experience, Pro Athlete, Elite VIP Exclusive) |
| `Price` | DECIMAL(10,2) | NOT NULL | - | ราคาแพ็กเกจ (บาท) |
| `DurationDays` | INT | NOT NULL | - | ระยะเวลาใช้งาน (วัน) |
| `PodQuota` | INT | NOT NULL | - | โควตาเข้าใช้งานห้อง Pod |
| `PtQuota` | INT | NOT NULL | - | โควตาเทรนเนอร์ส่วนตัว (PT) |
| `InBodyQuota` | INT | NOT NULL | - | โควตาวัดมวลร่างกาย InBody |
| `IsVip` | BOOLEAN | NULL | - | สถานะแพ็กเกจระดับ VIP |
| `Description` | TEXT | NULL | - | รายละเอียดแพ็กเกจ |

### 5. ตาราง `MemberSubscriptions` (สัญญาแพ็กเกจสมาชิก)
| ชื่อ Field | ชนิดข้อมูล | Null | Key | คำอธิบาย |
| :--- | :--- | :--- | :--- | :--- |
| `SubscriptionId` | INT | NOT NULL | PK | รหัสสัญญา |
| `UserId` | INT | NOT NULL | FK | อ้างอิง `Users.UserId` |
| `PackageId` | INT | NOT NULL | FK | อ้างอิง `Packages.PackageId` |
| `StartDate` | DATE | NOT NULL | - | วันเริ่มต้นสัญญา |
| `EndDate` | DATE | NOT NULL | - | วันสิ้นสุดสัญญา |
| `RemainingPods` | INT | NOT NULL | - | โควตา Pod คงเหลือ |
| `RemainingPT` | INT | NOT NULL | - | โควตา PT คงเหลือ |
| `RemainingInBody` | INT | NOT NULL | - | โควตา InBody คงเหลือ |
| `Status` | VARCHAR(20) | NULL | - | สถานะ (`Active`, `Expired`, `Cancelled`) |

### 6. ตาราง `Pods` (ห้องออกกำลังกายส่วนตัว)
| ชื่อ Field | ชนิดข้อมูล | Null | Key | คำอธิบาย |
| :--- | :--- | :--- | :--- | :--- |
| `PodId` | INT | NOT NULL | PK | รหัสห้อง Pod |
| `BranchId` | INT | NOT NULL | FK | อ้างอิง `Branches.BranchId` |
| `PodName` | VARCHAR(50) | NOT NULL | - | ชื่อห้อง (เช่น Pod 01: Solo Precision) |
| `PodType` | VARCHAR(50) | NOT NULL | - | ประเภทห้อง (เช่น Solo Precision, Strength & Power) |
| `Status` | VARCHAR(20) | NULL | - | สถานะห้อง (`Available`, `Occupied`, `Maintenance`) |

### 7. ตาราง `Trainers` (ข้อมูลเทรนเนอร์)
| ชื่อ Field | ชนิดข้อมูล | Null | Key | คำอธิบาย |
| :--- | :--- | :--- | :--- | :--- |
| `TrainerId` | INT | NOT NULL | PK | รหัสเทรนเนอร์ |
| `UserId` | INT | NOT NULL | FK, UNIQUE | อ้างอิง `Users.UserId` |
| `Specialty` | VARCHAR(100) | NULL | - | ความเชี่ยวชาญ |
| `Bio` | TEXT | NULL | - | ประวัติและประสบการณ์ |
| `HourlyRate` | DECIMAL(10,2) | NULL | - | อัตราค่าบริการต่อชั่วโมง |

### 8. ตาราง `Bookings` (การจองห้องและเทรนเนอร์)
| ชื่อ Field | ชนิดข้อมูล | Null | Key | คำอธิบาย |
| :--- | :--- | :--- | :--- | :--- |
| `BookingId` | INT | NOT NULL | PK | รหัสการจอง |
| `UserId` | INT | NOT NULL | FK | อ้างอิง `Users.UserId` |
| `PodId` | INT | NOT NULL | FK | อ้างอิง `Pods.PodId` |
| `TrainerId` | INT | NULL | FK | อ้างอิง `Trainers.TrainerId` |
| `BookingDate` | DATE | NOT NULL | - | วันที่จอง |
| `StartTime` | TIME | NOT NULL | - | เวลาเริ่มต้นรอบ |
| `EndTime` | TIME | NOT NULL | - | เวลาสิ้นสุดรอบ |
| `Status` | VARCHAR(20) | NULL | - | สถานะ (`Confirmed`, `Cancelled`, `Completed`) |
| `CreatedAt` | DATETIME | NULL | - | วันเวลาที่ทำรายการ |

### 9. ตาราง `Payments` (การชำระเงิน)
| ชื่อ Field | ชนิดข้อมูล | Null | Key | คำอธิบาย |
| :--- | :--- | :--- | :--- | :--- |
| `PaymentId` | INT | NOT NULL | PK | รหัสการชำระเงิน |
| `UserId` | INT | NOT NULL | FK | อ้างอิง `Users.UserId` |
| `PackageId` | INT | NOT NULL | FK | อ้างอิง `Packages.PackageId` |
| `Amount` | DECIMAL(10,2) | NOT NULL | - | ยอดเงินที่ชำระ |
| `PaymentMethod` | VARCHAR(30) | NOT NULL | - | ช่องทาง (`CreditCard`, `PromptPay`, `BankTransfer`) |
| `PaymentDate` | DATETIME | NULL | - | วันเวลาที่ชำระ |
| `Status` | VARCHAR(20) | NULL | - | สถานะ (`Pending`, `Success`, `Failed`) |
| `SlipReference` | VARCHAR(100) | NULL | - | เลขอ้างอิงสลิป/ใบเสร็จ |

### 10. ตาราง `CheckIns` (ประวัติการเช็คอินเข้าใช้บริการ)
| ชื่อ Field | ชนิดข้อมูล | Null | Key | คำอธิบาย |
| :--- | :--- | :--- | :--- | :--- |
| `CheckInId` | INT | NOT NULL | PK | รหัสการเช็คอิน |
| `UserId` | INT | NOT NULL | FK | อ้างอิง `Users.UserId` |
| `BookingId` | INT | NULL | FK | อ้างอิง `Bookings.BookingId` |
| `CheckInTime` | DATETIME | NULL | - | เวลาเช็คอิน |
| `CheckOutTime` | DATETIME | NULL | - | เวลาเช็คเอาท์ |
| `AccessMethod` | VARCHAR(30) | NULL | - | วิธีเข้าใช้งาน (`QR_Code`, `Turnstile_Card`, `Manual`) |

---

## ส่วนที่ 5: การจัดการข้อมูล ส่วนประมวลผลข้อมูล ส่วนควบคุม และส่วนแสดงผล

### 1. หน้า Login (เข้าสู่ระบบ)
#### 1.1 ViewModel ที่ใช้: `LoginViewModel`
```csharp
namespace PrivateGym.ViewModels;

public class LoginViewModel
{
    public string Email { get; set; }
    public string Password { get; set; }
    public string FullName { get; set; }
    public string MembershipPackage { get; set; }
    public string HomeBranch { get; set; }
}
```
#### 1.2 การทำงานอยู่ใน `LoginController` Action ที่ใช้ `Index` (GET, POST) และ `Logout`
#### 1.3 Controller Action (POST ตรวจสอบ Email/Phone + Password)
```csharp
[HttpPost]
public IActionResult Index(LoginViewModel data)
{
    string inputIdentifier = data.Email.Trim();
    var user = _db.Users
                  .Include(u => u.HomeBranch)
                  .Include(u => u.Role)
                  .FirstOrDefault(u => u.Email == inputIdentifier || u.Phone == inputIdentifier);

    if (user == null || !PasswordHelper.VerifyPassword(user, data.Password, out bool needsRehash))
    {
        ViewBag.Error = "อีเมลหรือรหัสผ่านไม่ถูกต้อง";
        return View("Index", data);
    }

    HttpContext.Session.SetInt32("UserId", user.UserId);
    HttpContext.Session.SetInt32("RoleId", user.RoleId);
    HttpContext.Session.SetString("RoleName", user.Role?.RoleName ?? "");
    HttpContext.Session.SetString("UserEmail", user.Email);

    string roleName = user.Role?.RoleName ?? "";
    if (string.Equals(roleName, "Admin", StringComparison.OrdinalIgnoreCase))
        return RedirectToAction("Index", "Admin");
    else if (string.Equals(roleName, "Staff", StringComparison.OrdinalIgnoreCase))
        return RedirectToAction("Index", "Staff", new { email = user.Email });
    else if (string.Equals(roleName, "Trainer", StringComparison.OrdinalIgnoreCase))
        return RedirectToAction("Index", "Trainer", new { email = user.Email });
    else if (string.Equals(roleName, "Accountant", StringComparison.OrdinalIgnoreCase))
        return RedirectToAction("Index", "Accountant", new { email = user.Email });

    return RedirectToAction("Index", "Customer", new { email = user.Email });
}
```
#### 1.4 ลำดับการทำงาน (Login)
1. ตรวจสอบข้อมูล Email/เบอร์โทร และรหัสผ่านว่ากรอกครบ
2. ค้นหาผู้ใช้จาก `Users` พร้อม `Role` และ `HomeBranch`
3. ตรวจสอบรหัสผ่านด้วย `PasswordHelper.VerifyPassword` และเช็คสถานะบัญชี
4. บันทึก `UserId`, `RoleId`, `RoleName`, `UserEmail` ลง Session
5. Redirect ไปหน้า Portal ตาม `RoleName`

#### 1.5 ตัวอย่างโค้ด View (`Views/Login/Index.cshtml`)
```html
<form asp-controller="Login" asp-action="Index" method="post">
    <div class="mb-3">
        <label class="form-label">อีเมล หรือ เบอร์โทรศัพท์</label>
        <input asp-for="Email" class="form-control" placeholder="example@privategym.club" required />
    </div>
    <div class="mb-3">
        <label class="form-label">รหัสผ่าน</label>
        <input asp-for="Password" type="password" class="form-control" placeholder="••••••••" required />
    </div>
    <button type="submit" class="btn btn-danger w-100">เข้าสู่ระบบ</button>
</form>
```

#### 1.6 การเชื่อมต่อฐานข้อมูล
| Table | Column ที่ใช้ |
| :--- | :--- |
| `Users` | `Email`, `Phone`, `PasswordHash`, `Status`, `RoleId`, `HomeBranchId` |
| `Roles` | `RoleId`, `RoleName` |
| `MemberSubscriptions` | `UserId`, `PackageId`, `Status` |

#### 1.7 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Login` ที่นี่)*

---

### 2. หน้า Register (สมัครสมาชิก)
#### 2.1 ViewModel ที่ใช้: `RegisterViewModel`
```csharp
namespace PrivateGym.ViewModels;

public class RegisterViewModel
{
    public string FullName { get; set; }
    public string Email { get; set; }
    public string Phone { get; set; }
    public string Password { get; set; }
    public string? ConfirmPassword { get; set; }
    public string? MembershipPackage { get; set; }
    public string? HomeBranch { get; set; }
    public string? PaymentMethod { get; set; }
}
```
#### 2.2 การทำงานอยู่ใน `RegisterController` Action ที่ใช้ `Index` (GET) และ `Register` (POST)
#### 2.3 ลำดับการทำงาน (Register)
1. ตรวจสอบข้อมูลบังคับ (ชื่อ, อีเมล, เบอร์โทร 10 หลัก, รหัสผ่าน)
2. ตรวจสอบ `Email` และ `Phone` ซ้ำใน `Users`
3. ค้นหา `RoleName == "Member"` จาก `Roles` และ `BranchId` จาก `Branches`
4. เข้ารหัสรหัสผ่านด้วย `PasswordHelper.HashPassword` แล้วบันทึกลง `Users`
5. เปิดสัญญาแพ็กเกจใน `MemberSubscriptions` และบันทึกการชำระเงินใน `Payments`
6. Redirect ไปหน้า `/Login`

#### 2.4 ตัวอย่างโค้ด View (`Views/Register/Index.cshtml`)
```html
<form asp-controller="Register" asp-action="Register" method="post">
    <input asp-for="FullName" class="form-control" placeholder="ชื่อ-นามสกุล" required />
    <input asp-for="Email" type="email" class="form-control" placeholder="อีเมล" required />
    <input asp-for="Phone" class="form-control" placeholder="เบอร์โทรศัพท์ 10 หลัก" required />
    <input asp-for="Password" type="password" class="form-control" placeholder="รหัสผ่าน" required />
    <select asp-for="HomeBranch" class="form-select"></select>
    <select asp-for="MembershipPackage" class="form-select"></select>
    <button type="submit" class="btn btn-danger w-100">สมัครสมาชิก</button>
</form>
```

#### 2.5 การเชื่อมต่อฐานข้อมูล
| Table | Column ที่ใช้ |
| :--- | :--- |
| `Users` | `FullName`, `Email`, `Phone`, `PasswordHash`, `RoleId`, `HomeBranchId` |
| `Roles` | `RoleId`, `RoleName` |
| `Branches` | `BranchId`, `BranchName` |
| `Packages` | `PackageId`, `PackageName`, `Price`, `DurationDays`, `PodQuota`, `PtQuota` |
| `MemberSubscriptions` | `UserId`, `PackageId`, `StartDate`, `EndDate`, `RemainingPods`, `RemainingPT` |
| `Payments` | `UserId`, `PackageId`, `Amount`, `PaymentMethod`, `Status` |

#### 2.6 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Register` ที่นี่)*

---

### 3. หน้า Public Website (Home, Packages, Facilities, Trainers, Contact)
#### 3.1 การทำงานอยู่ใน `HomeController` (`Index`, `Packages`, `Facilities`, `Trainers`, `Contact`, `BookTrial`)
#### 3.2 ลำดับการทำงาน
1. `Packages()`: ดึงรายการแพ็กเกจทั้งหมดจาก `Packages` เรียงตาม `Price`
2. `Facilities()`: เรียก `EnsureAllBranchesPodsAndTrainersSeeded` และดึง `Pods` พร้อม `Branch`
3. `Trainers()`: ดึงรายชื่อเทรนเนอร์จาก `Trainers` พร้อม `User` และ `HomeBranch`
4. `Contact()`: ดึงข้อมูลสาขาทั้งหมดจาก `Branches`

#### 3.3 ตารางฐานข้อมูลที่เกี่ยวข้อง
- `Packages`, `Pods`, `Trainers`, `Users`, `Branches`

#### 3.4 Output ของระบบในส่วน Public Website
*(วางรูปแคปหน้าจอ `/`, `/Home/Packages`, `/Home/Facilities`, `/Home/Trainers` ที่นี่)*

---

### 4. หน้า Customer Portal (สำหรับสมาชิก)
#### 4.1 การทำงานอยู่ใน `CustomerController` (ป้องกันสิทธิ์ด้วย `[SessionAuthorize("Member", "Admin")]`)
#### 4.2 ลำดับการทำงาน (BookSession & MyBookings)
1. `Index()`: แสดงโควตาคงเหลือ (`RemainingPods`, `RemainingPT`, `RemainingInBody`) และคิวจองถัดไป
2. `GetAvailableSlots()`: ดึงรายการจองของห้อง Pod ในวันที่เลือก พร้อม `.Include(b => b.User).ThenInclude(u => u!.Role)` เพื่อแยกสถานะ `เต็ม (มีผู้จองแล้ว)` vs `ปิดปรับปรุงเฉพาะรอบ` และเช็คเวลาปัจจุบัน (`UTC+7`)
3. `ConfirmBooking()`: บันทึก `Bookings` (`Confirmed`) และตัดโควตาใน `MemberSubscriptions`

#### 4.3 ตารางฐานข้อมูลที่เกี่ยวข้อง
- `Users`, `MemberSubscriptions`, `Packages`, `Pods`, `Trainers`, `Bookings`, `CheckIns`

#### 4.4 Output ของระบบในส่วน Customer Portal
*(วางรูปแคปหน้าจอ `/Customer`, `/Customer/BookSession`, `/Customer/MyBookings` ที่นี่)*

---

### 5. หน้า Staff Portal (สำหรับพนักงานประจำสาขา)
#### 5.1 การทำงานอยู่ใน `StaffController` (ป้องกันสิทธิ์ด้วย `[SessionAuthorize("Staff", "Admin")]`)
#### 5.2 ลำดับการทำงาน
1. `Index()`: แสดงคิวเช็คอินวันนี้, จำนวนผู้กำลังฝึกในห้อง Pod และ Pod Matrix
2. `Schedule()`: แสดงตาราง Master Schedule Grid รายวัน แยกสถานะ `BOOKED`, `IN ROOM`, `MAINT`, `DONE`, `PAST`
3. `Pods()`: จัดการสถานะห้อง Pod และล็อกรอบปิดปรับปรุงเฉพาะรอบ

#### 5.3 ตารางฐานข้อมูลที่เกี่ยวข้อง
- `Bookings`, `CheckIns`, `Pods`, `Branches`, `Users`, `Trainers`

#### 5.4 Output ของระบบในส่วน Staff Portal
*(วางรูปแคปหน้าจอ `/Staff`, `/Staff/Schedule`, `/Staff/Pods` ที่นี่)*

---

### 6. หน้า Trainer Portal (สำหรับเทรนเนอร์)
#### 6.1 การทำงานอยู่ใน `TrainerController` (ป้องกันสิทธิ์ด้วย `[SessionAuthorize("Trainer", "Admin")]`)
#### 6.2 ตารางฐานข้อมูลที่เกี่ยวข้อง
- `Trainers`, `Bookings`, `Users`, `Pods`
#### 6.3 Output ของระบบในส่วน Trainer Portal
*(วางรูปแคปหน้าจอ `/Trainer`, `/Trainer/Schedule` ที่นี่)*

---

### 7. หน้า Accountant Portal (สำหรับฝ่ายบัญชีและการเงิน)
#### 7.1 การทำงานอยู่ใน `AccountantController` (ป้องกันสิทธิ์ด้วย `[SessionAuthorize("Accountant", "Admin")]`)
#### 7.2 ตารางฐานข้อมูลที่เกี่ยวข้อง
- `Payments`, `MemberSubscriptions`, `Packages`, `Users`
#### 7.3 Output ของระบบในส่วน Accountant Portal
*(วางรูปแคปหน้าจอ `/Accountant`, `/Accountant/Payments` ที่นี่)*

---

### 8. หน้า Admin Portal (สำหรับผู้ดูแลระบบสูงสุด)
#### 8.1 การทำงานอยู่ใน `AdminController` (ป้องกันสิทธิ์ด้วย `[SessionAuthorize("Admin")]`)
#### 8.2 ลำดับการทำงาน
1. `Index()`: สรุป KPI ภาพรวมทุกสาขา
2. `Members()`, `Staff()`, `Trainers()`: จัดการข้อมูลผู้ใช้แต่ละ Role โดยอ้างอิง `RoleName` และเข้ารหัสรหัสผ่านด้วย `PasswordHelper.HashPassword`
3. `PackagesAndPods()`, `Bookings()`, `CheckIns()`, `Payments()`, `Reports()`: ควบคุมและตรวจสอบข้อมูลทั้งระบบ
#### 8.3 ตารางฐานข้อมูลที่เกี่ยวข้อง
- ทุกตารางในระบบ (`Users`, `Roles`, `Branches`, `Packages`, `MemberSubscriptions`, `Pods`, `Trainers`, `Bookings`, `Payments`, `CheckIns`)
#### 8.4 Output ของระบบในส่วน Admin Portal
*(วางรูปแคปหน้าจอ `/Admin`, `/Admin/Members`, `/Admin/Staff` ที่นี่)*

---

---

## ส่วนที่ 6: รายละเอียด ViewModel, Controller และ View ทุกหน้าจอในระบบ


### Public Website (`HomeController`)

### 1. หน้า `Index`
#### 1.1 ViewModel / Model ที่ใช้
- `(ใช้ ViewBag / Model จาก Controller)`

#### 1.2 Controller Action (`HomeController.Index`)
```csharp
public IActionResult Index()
    {
        ViewBag.Packages = _db.Packages.OrderBy(p => p.Price).ToList();
        ViewBag.Branches = _db.Branches.ToList();
        return View();
    }

    // 1. หน้าแพ็กเกจและราคาสมาชิก (Packages & Pricing)
    public IActionResult Packages()
    {
        var packages = _db.Packages.OrderBy(p => p.Price).ToList();
        return View(packages);
    }

    // 2. หน้าสิ่งอำนวยความสะดวกและห้องซ้อมส่วนตัว (Facilities & Private Pods)
    public IActionResult Facilities()
    {
        Csi402dbContext.EnsureAllBranchesPodsAndTrainersSeeded(_db);
        var pods = _db.Pods
            .Include(p => p.Branch)
            .OrderBy(p => p.PodId)
            .ToList();
        ViewBag.Branches = _db.Branches.OrderBy(b => b.BranchId).ToList();
        return View(pods);
    }
```

#### 1.3 ตัวอย่างโค้ด View (`Views/Home/Index.cshtml`)
```html
@{
    ViewData["Title"] = "หน้าแรก - Luxury Athletic & Private Pods";
    Layout = "_Nav_HomeLayout";
    var homeBranches = ViewBag.Branches as List<PrivateGym.Models.Branch> ?? new List<PrivateGym.Models.Branch>();
    var firstBranch = homeBranches.FirstOrDefault();
    string branchNamesSummary = homeBranches.Any()
        ? string.Join(" \u2022 ", homeBranches.Select(b => b.BranchName.Replace("สาขา", "")))
        : "สุขุมวิท 39 \u2022 ทองหล่อ \u2022 อารีย์";
}

<!-- =========================================================
     1. HERO SECTION
     ========================================================= -->
<section class="pg-hero">
    <!-- 
        =========================================================================
        จุดใส่รูปภาพ Hero Background
        =========================================================================
    -->
    <div class="pg-hero-bg" style="background-image: url('/images/hero-bg.jpg');"></div>
    <div class="pg-hero-overlay"></div>

    <div class="pg-container">
        <div class="pg-hero-content">
            <div class="pg-tag-red">FIRST PRIVATE ATHLETIC CLUB IN THAILAND</div>
            <h1 class="pg-hero-title">TRAIN BETTER.<br>LIVE BETTER.</h1>
            <p class="pg-hero-desc">
                สัมผัสประสบการณ์ฝึกซ้อมระดับส่วนตัวไร้ผู้คนรบกวน ควบคุมสภาพแวดล้อมได้เอง 100% สมาธิเต็มเปี่ยม 
                ด้วยระบบความปลอดภัยและสิ่งอำนวยความสะดวกมาตรฐานสากล
            </p>

            <div class="pg-hero-bullets">
                <div class="pg-hero-bullet-item">
                    <svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/></svg>
                    <span>100% Private Pod Suites</span>
```

#### 1.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Home/Index` ที่นี่)*


### 2. หน้า `Packages`
#### 2.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.Package>`

#### 2.2 Controller Action (`HomeController.Packages`)
```csharp
public IActionResult Packages()
    {
        var packages = _db.Packages.OrderBy(p => p.Price).ToList();
        return View(packages);
    }

    // 2. หน้าสิ่งอำนวยความสะดวกและห้องซ้อมส่วนตัว (Facilities & Private Pods)
    public IActionResult Facilities()
    {
        Csi402dbContext.EnsureAllBranchesPodsAndTrainersSeeded(_db);
        var pods = _db.Pods
            .Include(p => p.Branch)
            .OrderBy(p => p.PodId)
            .ToList();
        ViewBag.Branches = _db.Branches.OrderBy(b => b.BranchId).ToList();
        return View(pods);
    }

    // 3. หน้าทีมโค้ชผู้ฝึกสอน (Trainers & Coaches)
    public IActionResult Trainers()
    {
        Csi402dbContext.EnsureAllBranchesPodsAndTrainersSeeded(_db);
        var trainers = _db.Trainers
            .Include(t => t.User)
                .ThenInclude(u => u.HomeBranch)
```

#### 2.3 ตัวอย่างโค้ด View (`Views/Home/Packages.cshtml`)
```html
@model List<PrivateGym.Models.Package>

@{
    ViewData["Title"] = "แพ็กเกจสมาชิกและอัตราค่าบริการ";
    Layout = "_Nav_HomeLayout";
    var packages = Model ?? new List<PrivateGym.Models.Package>();
}

<style>
    .dp-wrap {
        padding-top: 120px;
        padding-bottom: 96px;
    }

    .dp-hero-row {
        display: flex;
        justify-content: space-between;
        align-items: flex-end;
        gap: 24px;
        flex-wrap: wrap;
        margin-bottom: 48px;
    }

    .dp-h1 {
        font-size: 42px;
        font-weight: 900;
        color: #ffffff;
        line-height: 1.12;
        letter-spacing: -0.8px;
        margin: 10px 0 14px 0;
    }

    .dp-lead {
        font-size: 14.5px;
        color: #a1a1aa;
```

#### 2.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Home/Packages` ที่นี่)*


### 3. หน้า `Facilities`
#### 3.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.Pod>`

#### 3.2 Controller Action (`HomeController.Facilities`)
```csharp
public IActionResult Facilities()
    {
        Csi402dbContext.EnsureAllBranchesPodsAndTrainersSeeded(_db);
        var pods = _db.Pods
            .Include(p => p.Branch)
            .OrderBy(p => p.PodId)
            .ToList();
        ViewBag.Branches = _db.Branches.OrderBy(b => b.BranchId).ToList();
        return View(pods);
    }

    // 3. หน้าทีมโค้ชผู้ฝึกสอน (Trainers & Coaches)
    public IActionResult Trainers()
    {
        Csi402dbContext.EnsureAllBranchesPodsAndTrainersSeeded(_db);
        var trainers = _db.Trainers
            .Include(t => t.User)
                .ThenInclude(u => u.HomeBranch)
            .OrderBy(t => t.TrainerId)
            .ToList();
        ViewBag.Branches = _db.Branches.OrderBy(b => b.BranchId).ToList();
        return View(trainers);
    }

    // 4. หน้าสาขาและติดต่อสอบถาม (Contact & Location)
```

#### 3.3 ตัวอย่างโค้ด View (`Views/Home/Facilities.cshtml`)
```html
@model List<PrivateGym.Models.Pod>

@{
    ViewData["Title"] = "สิ่งอำนวยความสะดวกและเทคโนโลยีห้องฝึก";
    Layout = "_Nav_HomeLayout";
    var pods = Model ?? new List<PrivateGym.Models.Pod>();
}

<style>
    .df-wrap {
        padding-top: 120px;
        padding-bottom: 96px;
    }

    .df-hero {
        display: flex;
        justify-content: space-between;
        align-items: flex-end;
        gap: 24px;
        flex-wrap: wrap;
        margin-bottom: 56px;
    }

    .df-h1 {
        font-size: 42px;
        font-weight: 900;
        color: #ffffff;
        line-height: 1.12;
        margin: 10px 0 14px 0;
    }

    .df-section-gap {
        margin-top: 76px;
        padding-top: 56px;
        border-top: 1px solid #1b1b22;
```

#### 3.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Home/Facilities` ที่นี่)*


### 4. หน้า `Trainers`
#### 4.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.Trainer>`

#### 4.2 Controller Action (`HomeController.Trainers`)
```csharp
public IActionResult Trainers()
    {
        Csi402dbContext.EnsureAllBranchesPodsAndTrainersSeeded(_db);
        var trainers = _db.Trainers
            .Include(t => t.User)
                .ThenInclude(u => u.HomeBranch)
            .OrderBy(t => t.TrainerId)
            .ToList();
        ViewBag.Branches = _db.Branches.OrderBy(b => b.BranchId).ToList();
        return View(trainers);
    }

    // 4. หน้าสาขาและติดต่อสอบถาม (Contact & Location)
    public IActionResult Contact()
    {
        var branches = _db.Branches.ToList();
        return View(branches);
    }

    // POST: /Home/BookTrial (รับฟอร์มจองทดลองเล่นจากหน้าแรก / หน้า Contact)
    [HttpPost]
    public IActionResult BookTrial(string fullName, string phone, string email, string branch, string? returnAction = "Index")
    {
        TempData["TrialSuccess"] = $"รับคำขอจองรอบทดลองฝึกของคุณ {fullName} ({branch}) เรียบร้อยแล้ว! ทีมงานจะติดต่อกลับทางเบอร์ {phone} เพื่อยืนยันเวลาครับ";
        if (returnAction == "Contact")
```

#### 4.3 ตัวอย่างโค้ด View (`Views/Home/Trainers.cshtml`)
```html
@model List<PrivateGym.Models.Trainer>

@{
    ViewData["Title"] = "ทีมโค้ชและผู้เชี่ยวชาญการฝึกสอน";
    Layout = "_Nav_HomeLayout";
    var trainers = Model ?? new List<PrivateGym.Models.Trainer>();
}

<style>
    .dt-wrap {
        padding-top: 120px;
        padding-bottom: 96px;
    }

    .dt-hero {
        display: flex;
        justify-content: space-between;
        align-items: flex-end;
        gap: 24px;
        flex-wrap: wrap;
        margin-bottom: 36px;
    }

    .dt-h1 {
        font-size: 42px;
        font-weight: 900;
        color: #ffffff;
        line-height: 1.12;
        margin: 10px 0 14px 0;
    }

    .dt-section-gap {
        margin-top: 76px;
        padding-top: 56px;
        border-top: 1px solid #1b1b22;
```

#### 4.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Home/Trainers` ที่นี่)*


### 5. หน้า `Contact`
#### 5.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.Branch>`

#### 5.2 Controller Action (`HomeController.Contact`)
```csharp
public IActionResult Contact()
    {
        var branches = _db.Branches.ToList();
        return View(branches);
    }

    // POST: /Home/BookTrial (รับฟอร์มจองทดลองเล่นจากหน้าแรก / หน้า Contact)
    [HttpPost]
    public IActionResult BookTrial(string fullName, string phone, string email, string branch, string? returnAction = "Index")
    {
        TempData["TrialSuccess"] = $"รับคำขอจองรอบทดลองฝึกของคุณ {fullName} ({branch}) เรียบร้อยแล้ว! ทีมงานจะติดต่อกลับทางเบอร์ {phone} เพื่อยืนยันเวลาครับ";
        if (returnAction == "Contact")
        {
            return RedirectToAction("Contact");
        }
        return RedirectToAction("Index");
    }

    public IActionResult Privacy()
    {
        return View();
    }
}
```

#### 5.3 ตัวอย่างโค้ด View (`Views/Home/Contact.cshtml`)
```html
@model List<PrivateGym.Models.Branch>

@{
    ViewData["Title"] = "ติดต่อเราและนัดหมายเข้าชมสถานที่";
    Layout = "_Nav_HomeLayout";
    var branches = Model ?? new List<PrivateGym.Models.Branch>();
    var firstBranch = branches.FirstOrDefault();
}

<style>
    .dc-wrap {
        padding-top: 120px;
        padding-bottom: 96px;
    }

    .dc-h1 {
        font-size: 40px;
        font-weight: 900;
        color: #ffffff;
        margin: 0 0 10px 0;
    }

    .dc-main-grid {
        display: grid;
        grid-template-columns: 0.95fr 1.05fr;
        gap: 28px;
        margin-top: 40px;
        margin-bottom: 76px;
        align-items: start;
    }

    .dc-card {
        background: #121216;
        border: 1px solid #24242c;
        border-radius: 18px;
```

#### 5.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Home/Contact` ที่นี่)*


### 6. หน้า `BookTrial`
#### 6.1 Controller Action (`HomeController.BookTrial(string fullName, string phone, string email, string branch, string? returnAction = "Index")`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
[HttpPost]
    public IActionResult BookTrial(string fullName, string phone, string email, string branch, string? returnAction = "Index")
    {
        TempData["TrialSuccess"] = $"รับคำขอจองรอบทดลองฝึกของคุณ {fullName} ({branch}) เรียบร้อยแล้ว! ทีมงานจะติดต่อกลับทางเบอร์ {phone} เพื่อยืนยันเวลาครับ";
        if (returnAction == "Contact")
        {
            return RedirectToAction("Contact");
        }
        return RedirectToAction("Index");
    }

    public IActionResult Privacy()
    {
        return View();
    }
}
```


### 7. หน้า `Privacy`
#### 7.1 ViewModel / Model ที่ใช้
- `(ใช้ ViewBag / Model จาก Controller)`

#### 7.2 Controller Action (`HomeController.Privacy`)
```csharp
public IActionResult Privacy()
    {
        return View();
    }
}
```

#### 7.3 ตัวอย่างโค้ด View (`Views/Home/Privacy.cshtml`)
```html
﻿@{
    ViewData["Title"] = "Privacy Policy";
}
<h1>@ViewData["Title"]</h1>

<p>Use this page to detail your site's privacy policy.</p>
```

#### 7.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Home/Privacy` ที่นี่)*



### Customer Portal (`CustomerController`)

### 1. หน้า `Index`
#### 1.1 ViewModel / Model ที่ใช้
- `@model PrivateGym.ViewModels.CustomerDashboardViewModel`

#### 1.2 Controller Action (`CustomerController.Index`)
```csharp
public IActionResult Index(string? email, string? fullName, string? membershipPackage, string? homeBranch)
    {
        // 1. ค้นหาข้อมูล User จากฐานข้อมูลจริง
        User? user = null;
        if (!string.IsNullOrWhiteSpace(email))
        {
            user = _db.Users
                      .Include(u => u.HomeBranch)
                      .Include(u => u.MemberSubscriptions)
                          .ThenInclude(ms => ms.Package)
                      .FirstOrDefault(u => u.Email == email.Trim() || u.Phone == email.Trim());
        }

        // หากไม่ได้ส่ง email มา ให้ค้นหาจากผู้ใช้ล่าสุดในฐานข้อมูล
        if (user == null)
        {
            user = _db.Users
                      .Include(u => u.HomeBranch)
                      .Include(u => u.MemberSubscriptions)
                          .ThenInclude(ms => ms.Package)
                      .OrderByDescending(u => u.UserId)
                      .FirstOrDefault();
        }

        // 2. ดึงสิทธิ์แพ็กเกจปัจจุบันที่กำลังใช้งานอยู่ (StartDate <= วันนี้)
```

#### 1.3 ตัวอย่างโค้ด View (`Views/Customer/Index.cshtml`)
```html
@model PrivateGym.ViewModels.CustomerDashboardViewModel

@{
    ViewData["Title"] = "หน้าแรกสมาชิก";
    Layout = "~/Views/Shared/Customer/_CustomerLayout.cshtml";

    string expThai = (Model?.ExperienceLevel ?? "Intermediate") switch
    {
        "Beginner" => "ผู้เริ่มต้น (Beginner)",
        "Advanced" => "ขั้นสูง / นักกีฬา (Advanced)",
        _ => "ปานกลาง (Intermediate)"
    };

    string bodySpecText = (Model?.Height != null || Model?.Weight != null)
        ? $"{(Model.Height.HasValue ? $"{Model.Height:0.#} ซม." : "-")} / {(Model.Weight.HasValue ? $"{Model.Weight:0.#} กก." : "-")}"
        : "ยังไม่ระบุสัดส่วน";

    string goalText = !string.IsNullOrWhiteSpace(Model?.FitnessGoal)
        ? Model.FitnessGoal
        : "เพิ่มมวลกล้ามเนื้อและพัฒนาความแข็งแรง";

    var nextBk = Model?.NextBooking;
    bool nextBkCheckedIn = nextBk?.CheckIns != null && nextBk.CheckIns.Any();
    var todayDate = DateOnly.FromDateTime(DateTime.Today);
    bool isNextToday = nextBk != null && nextBk.BookingDate == todayDate;

    string nextPodShort = "POD 01";
    if (nextBk?.Pod?.PodName != null)
    {
        var raw = nextBk.Pod.PodName;
        nextPodShort = raw.Contains(":") ? raw.Split(':')[0].Trim().ToUpper() : raw;
    }

    int daysLeft = Model?.DaysRemaining ?? 30;
    int progressPct = Math.Clamp((int)Math.Round(daysLeft * 100.0 / 30.0), 8, 100);
```

#### 1.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Customer/Index` ที่นี่)*


### 2. หน้า `EditProfile`
#### 2.1 ViewModel / Model ที่ใช้
- `@model PrivateGym.Models.User`

#### 2.2 Controller Action (`CustomerController.EditProfile`)
```csharp
public IActionResult EditProfile(string? email, int? id)
    {
        User? user = null;

        // 1. ค้นหา User ตาม id หรือ email ที่ส่งมา
        if (id.HasValue && id.Value > 0)
        {
            user = (from u in _db.Users
                    where u.UserId == id.Value
                    select u).Include(u => u.HomeBranch).FirstOrDefault();
        }
        else if (!string.IsNullOrWhiteSpace(email))
        {
            string cleanEmail = email.Trim();
            user = (from u in _db.Users
                    where u.Email == cleanEmail || u.Phone == cleanEmail
                    select u).Include(u => u.HomeBranch).FirstOrDefault();
        }

        // หากไม่มีพารามิเตอร์ ให้ดึงบัญชีสมาชิกล่าสุดในฐานข้อมูล
        if (user == null)
        {
            user = _db.Users
                      .Include(u => u.HomeBranch)
                      .OrderByDescending(u => u.UserId)
```

#### 2.3 ตัวอย่างโค้ด View (`Views/Customer/EditProfile.cshtml`)
```html
@model PrivateGym.Models.User
@using PrivateGym.Models
@{
    ViewData["Title"] = "ข้อมูลส่วนตัว";
    Layout = "~/Views/Shared/Customer/_CustomerLayout.cshtml";
    var branches = ViewBag.Branches as List<Branch> ?? new List<Branch>();
    string initialChar = !string.IsNullOrEmpty(Model.FullName)
        ? Model.FullName.TrimStart("คุณ".ToCharArray()).Trim().FirstOrDefault().ToString()
        : "P";
}

<style>
    .ep-quick-menu-grid {
        display: grid;
        grid-template-columns: repeat(2, 1fr);
        gap: 12px;
        margin-bottom: 22px;
    }

    .ep-quick-btn-card {
        background: #141419;
        border: 1px solid #282834;
        border-radius: 13px;
        padding: 15px 18px;
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 12px;
        text-decoration: none;
        transition: all 0.18s ease;
    }

    .ep-quick-btn-card:hover {
        border-color: #e50914;
        background: #181820;
```

#### 2.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Customer/EditProfile` ที่นี่)*


### 3. หน้า `EditProfile`
#### 3.1 ViewModel / Model ที่ใช้
- `@model PrivateGym.Models.User`

#### 3.2 Controller Action (`CustomerController.EditProfile`)
```csharp
[HttpPost]
    public IActionResult EditProfile(User data, string? newPassword)
    {
        // 1. ค้นหา Record เดิมจากฐานข้อมูลด้วย UserId
        var user = (from u in _db.Users
                    where u.UserId == data.UserId
                    select u).FirstOrDefault();

        if (user != null)
        {
            // 2. อัปเดตข้อมูลตามที่ผู้ใช้แก้ไข
            user.FullName = data.FullName;
            user.Phone = data.Phone;
            
            // หากมีการกรอกรหัสผ่านใหม่เข้ามา ให้อัปเดตรหัสผ่าน
            if (!string.IsNullOrWhiteSpace(newPassword))
            {
                user.PasswordHash = newPassword;
            }

            user.Gender = data.Gender;
            user.Height = data.Height;
            user.Weight = data.Weight;
            user.ExperienceLevel = data.ExperienceLevel;
            user.FitnessGoal = data.FitnessGoal;
```

#### 3.3 ตัวอย่างโค้ด View (`Views/Customer/EditProfile.cshtml`)
```html
@model PrivateGym.Models.User
@using PrivateGym.Models
@{
    ViewData["Title"] = "ข้อมูลส่วนตัว";
    Layout = "~/Views/Shared/Customer/_CustomerLayout.cshtml";
    var branches = ViewBag.Branches as List<Branch> ?? new List<Branch>();
    string initialChar = !string.IsNullOrEmpty(Model.FullName)
        ? Model.FullName.TrimStart("คุณ".ToCharArray()).Trim().FirstOrDefault().ToString()
        : "P";
}

<style>
    .ep-quick-menu-grid {
        display: grid;
        grid-template-columns: repeat(2, 1fr);
        gap: 12px;
        margin-bottom: 22px;
    }

    .ep-quick-btn-card {
        background: #141419;
        border: 1px solid #282834;
        border-radius: 13px;
        padding: 15px 18px;
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 12px;
        text-decoration: none;
        transition: all 0.18s ease;
    }

    .ep-quick-btn-card:hover {
        border-color: #e50914;
        background: #181820;
```

#### 3.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Customer/EditProfile` ที่นี่)*


### 4. หน้า `BookSession`
#### 4.1 ViewModel / Model ที่ใช้
- `@model PrivateGym.ViewModels.BookSessionViewModel`

#### 4.2 Controller Action (`CustomerController.BookSession`)
```csharp
public IActionResult BookSession(string? email)
    {
        // 1. หา User ปัจจุบัน
        var user = GetCurrentUser(email);
        if (user == null) return RedirectToAction("Index", "Login");

        // 2. ดึงสิทธิ์แพ็กเกจปัจจุบันที่กำลังใช้งานอยู่ (StartDate <= วันนี้)
        var todayForSub = DateOnly.FromDateTime(DateTime.Today);
        var subscription = user.MemberSubscriptions
            .Where(s => s.Status == "Active" && s.StartDate <= todayForSub)
            .OrderByDescending(s => s.SubscriptionId)
            .FirstOrDefault()
            ?? user.MemberSubscriptions
            .Where(s => s.Status == "Active")
            .OrderByDescending(s => s.SubscriptionId)
            .FirstOrDefault();

        bool isVip = subscription?.Package?.IsVip ?? false;
        int remainingPods = isVip ? 999 : (subscription?.RemainingPods ?? 0);
        int remainingPt = isVip ? 999 : (subscription?.RemainingPt ?? 0);

        // 3. เตรียมสาขา และตรวจสอบข้อมูล Pods & Trainers ครบทั้ง 3 สาขา (12 Pods / 12 Trainers)
        var branches = _db.Branches.OrderBy(b => b.BranchId).ToList();
        int defaultBranchId = user.HomeBranchId ?? branches.FirstOrDefault()?.BranchId ?? 1;

```

#### 4.3 ตัวอย่างโค้ด View (`Views/Customer/BookSession.cshtml`)
```html
@model PrivateGym.ViewModels.BookSessionViewModel

@{
    ViewData["Title"] = "จองบริการรอบฝึกส่วนตัว (Book a Session)";
    Layout = "~/Views/Shared/Customer/_CustomerLayout.cshtml";

    var today = DateTime.Today;
    var thaiCulture = new System.Globalization.CultureInfo("th-TH");
    
    // หาวันจันทร์ของสัปดาห์ปัจจุบัน (Monday of this week)
    int diffFromMonday = (7 + (int)today.DayOfWeek - (int)DayOfWeek.Monday) % 7;
    var mondayThisWeek = today.AddDays(-diffFromMonday);

    // สร้างลิสต์ 7 วันของสัปดาห์ (จันทร์ - อาทิตย์)
    var weekDays = new List<dynamic>();
    for (int i = 0; i < 7; i++)
    {
        var dayDate = mondayThisWeek.AddDays(i);
        string shortDayName = dayDate.DayOfWeek switch
        {
            DayOfWeek.Monday => "จ.",
            DayOfWeek.Tuesday => "อ.",
            DayOfWeek.Wednesday => "พ.",
            DayOfWeek.Thursday => "พฤ.",
            DayOfWeek.Friday => "ศ.",
            DayOfWeek.Saturday => "ส.",
            DayOfWeek.Sunday => "อา.",
            _ => dayDate.ToString("ddd", thaiCulture)
        };
        weekDays.Add(new
        {
            DayName = shortDayName,
            DayNumber = dayDate.Day,
            Date = DateOnly.FromDateTime(dayDate),
            IsPast = dayDate < today,
```

#### 4.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Customer/BookSession` ที่นี่)*


### 5. หน้า `BookSession`
#### 5.1 ViewModel / Model ที่ใช้
- `@model PrivateGym.ViewModels.BookSessionViewModel`

#### 5.2 Controller Action (`CustomerController.BookSession`)
```csharp
[HttpPost]
    public IActionResult BookSession(BookSessionViewModel form)
    {
        bool isAjax = Request.Headers["X-Requested-With"] == "XMLHttpRequest" || 
                      Request.Headers["Accept"].ToString().Contains("application/json");

        try
        {
            // 1. ตรวจสอบ User และ Subscription
            User? user = null;
            if (form.UserId > 0)
            {
                user = _db.Users
                    .Include(u => u.MemberSubscriptions)
                        .ThenInclude(ms => ms.Package)
                    .FirstOrDefault(u => u.UserId == form.UserId);
            }

            if (user == null && !string.IsNullOrWhiteSpace(form.Email))
            {
                user = GetCurrentUser(form.Email);
            }

            if (user == null)
            {
```

#### 5.3 ตัวอย่างโค้ด View (`Views/Customer/BookSession.cshtml`)
```html
@model PrivateGym.ViewModels.BookSessionViewModel

@{
    ViewData["Title"] = "จองบริการรอบฝึกส่วนตัว (Book a Session)";
    Layout = "~/Views/Shared/Customer/_CustomerLayout.cshtml";

    var today = DateTime.Today;
    var thaiCulture = new System.Globalization.CultureInfo("th-TH");
    
    // หาวันจันทร์ของสัปดาห์ปัจจุบัน (Monday of this week)
    int diffFromMonday = (7 + (int)today.DayOfWeek - (int)DayOfWeek.Monday) % 7;
    var mondayThisWeek = today.AddDays(-diffFromMonday);

    // สร้างลิสต์ 7 วันของสัปดาห์ (จันทร์ - อาทิตย์)
    var weekDays = new List<dynamic>();
    for (int i = 0; i < 7; i++)
    {
        var dayDate = mondayThisWeek.AddDays(i);
        string shortDayName = dayDate.DayOfWeek switch
        {
            DayOfWeek.Monday => "จ.",
            DayOfWeek.Tuesday => "อ.",
            DayOfWeek.Wednesday => "พ.",
            DayOfWeek.Thursday => "พฤ.",
            DayOfWeek.Friday => "ศ.",
            DayOfWeek.Saturday => "ส.",
            DayOfWeek.Sunday => "อา.",
            _ => dayDate.ToString("ddd", thaiCulture)
        };
        weekDays.Add(new
        {
            DayName = shortDayName,
            DayNumber = dayDate.Day,
            Date = DateOnly.FromDateTime(dayDate),
            IsPast = dayDate < today,
```

#### 5.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Customer/BookSession` ที่นี่)*


### 6. หน้า `CheckSlots`
#### 6.1 Controller Action (`CustomerController.CheckSlots(int podId, string? date, int? trainerId)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult CheckSlots(int podId, string? date, int? trainerId)
    {
        DateOnly bookingDate;
        if (!string.IsNullOrEmpty(date) && DateOnly.TryParseExact(date, "yyyy-MM-dd", System.Globalization.CultureInfo.InvariantCulture, System.Globalization.DateTimeStyles.None, out var parsedDate))
        {
            if (parsedDate.Year > 2400)
                bookingDate = new DateOnly(parsedDate.Year - 543, parsedDate.Month, parsedDate.Day);
            else
                bookingDate = parsedDate;
        }
        else if (!string.IsNullOrEmpty(date) && DateOnly.TryParse(date, out var fallbackDate))
        {
            if (fallbackDate.Year > 2400)
                bookingDate = new DateOnly(fallbackDate.Year - 543, fallbackDate.Month, fallbackDate.Day);
            else
                bookingDate = fallbackDate;
        }
        else
        {
            bookingDate = DateOnly.FromDateTime(DateTime.Today);
        }

        // จับคู่ podId ให้ตรงกับตาราง Pods ในฐานข้อมูลเหมือนตอน POST
        var allPods = _db.Pods.OrderBy(p => p.PodId).ToList();
        int requestedPod = podId > 0 ? podId : 1;
```


### 7. หน้า `MyBookings`
#### 7.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.Booking>`

#### 7.2 Controller Action (`CustomerController.MyBookings`)
```csharp
public IActionResult MyBookings(string? email, string? tab = "upcoming")
    {
        var user = GetCurrentUser(email);
        if (user == null) return RedirectToAction("Index", "Login");

        // ซิงค์สถานะรายการที่เคยเช็กอินแล้วและหมดเวลา ให้เปลี่ยนเป็น Completed อัตโนมัติ
        SyncExpiredCheckIns(user.UserId);

        var bookings = _db.Bookings
            .Include(b => b.Pod)
                .ThenInclude(p => p.Branch)
            .Include(b => b.Trainer)
                .ThenInclude(t => t!.User)
            .Include(b => b.CheckIns)
            .Where(b => b.UserId == user.UserId)
            .OrderByDescending(b => b.BookingDate)
            .ThenByDescending(b => b.StartTime)
            .ToList();

        var todayForSub = DateOnly.FromDateTime(DateTime.Today);
        var subscription = user.MemberSubscriptions
            .Where(s => s.Status == "Active" && s.StartDate <= todayForSub)
            .OrderByDescending(s => s.SubscriptionId)
            .FirstOrDefault()
            ?? user.MemberSubscriptions
```

#### 7.3 ตัวอย่างโค้ด View (`Views/Customer/MyBookings.cshtml`)
```html
@model List<PrivateGym.Models.Booking>

@{
    ViewData["Title"] = "การจองของฉันและบัตรผ่านเข้าห้อง";
    Layout = "~/Views/Shared/Customer/_CustomerLayout.cshtml";

    var allBookings = Model ?? new List<PrivateGym.Models.Booking>();
    var todayDate = DateOnly.FromDateTime(DateTime.Today);
    var nowTime = TimeOnly.FromDateTime(DateTime.Now);
    string activeTab = (ViewBag.ActiveTab as string ?? "upcoming").ToLower();

    // ฟังก์ชันตรวจสอบว่ารอบจองเลยเวลาสิ้นสุด (EndTime) ไปหรือยัง และมีการเช็กอินเข้าห้องจริงหรือไม่
    bool IsSessionExpired(PrivateGym.Models.Booking b) =>
        b.BookingDate < todayDate || (b.BookingDate == todayDate && b.EndTime <= nowTime);

    bool HasCheckIn(PrivateGym.Models.Booking b) =>
        b.CheckIns != null && b.CheckIns.Any();

    // แยกกลุ่มรายการตามเวลาจริงและสถานะการเช็กอิน:
    // 1. การจองที่กำลังจะมาถึง / กำลังซ้อมอยู่ในห้อง (Confirmed และยังไม่เลยเวลา EndTime)
    var upcomingList = allBookings
        .Where(b => b.Status == "Confirmed" && !IsSessionExpired(b))
        .OrderBy(b => b.BookingDate)
        .ThenBy(b => b.StartTime)
        .ToList();

    // 2. ประวัติการใช้งาน (รวมทั้งที่เข้าฝึกซ้อมสำเร็จ Completed และที่เลยเวลา EndTime โดยไม่ได้เช็กอิน No-Show)
    var historyList = allBookings
        .Where(b => b.Status == "Completed" || (b.Status == "Confirmed" && IsSessionExpired(b)))
        .OrderByDescending(b => b.BookingDate)
        .ThenByDescending(b => b.StartTime)
        .ToList();

    // 3. ยกเลิกแล้ว (Cancelled)
    var cancelledList = allBookings
```

#### 7.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Customer/MyBookings` ที่นี่)*


### 8. หน้า `CheckInSession`
#### 8.1 Controller Action (`CustomerController.CheckInSession(int bookingId, string? email)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
[HttpPost]
    public IActionResult CheckInSession(int bookingId, string? email)
    {
        var user = GetCurrentUser(email);
        if (user == null) return RedirectToAction("Index", "Login");

        var booking = _db.Bookings
            .Include(b => b.Pod)
            .Include(b => b.CheckIns)
            .FirstOrDefault(b => b.BookingId == bookingId && b.UserId == user.UserId);

        if (booking == null || booking.Status != "Confirmed")
        {
            TempData["Error"] = "ไม่พบรายการจองที่สามารถเช็กอินเข้าห้องได้ครับ";
            return RedirectToAction("MyBookings", new { email = user.Email });
        }

        var today = DateOnly.FromDateTime(DateTime.Today);
        var nowTime = TimeOnly.FromDateTime(DateTime.Now);
        bool isExpired = booking.BookingDate < today || (booking.BookingDate == today && booking.EndTime <= nowTime);

        if (isExpired)
        {
            TempData["Error"] = "รายการจองนี้เลยเวลาสิ้นสุดเซสชันไปแล้ว ระบบได้ย้ายไปยังหน้าประวัติการใช้งาน (ไม่ได้เข้าใช้งาน) เรียบร้อยแล้วครับ";
            return RedirectToAction("MyBookings", new { email = user.Email, tab = "history" });
```


### 9. หน้า `CheckOutSession`
#### 9.1 Controller Action (`CustomerController.CheckOutSession(int bookingId, string? email)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
[HttpPost]
    public IActionResult CheckOutSession(int bookingId, string? email)
    {
        var user = GetCurrentUser(email);
        if (user == null) return RedirectToAction("Index", "Login");

        var booking = _db.Bookings
            .Include(b => b.Pod)
            .Include(b => b.CheckIns)
            .FirstOrDefault(b => b.BookingId == bookingId && b.UserId == user.UserId);

        if (booking == null)
        {
            TempData["Error"] = "ไม่พบรายการจองที่ต้องการเช็กเอาต์ครับ";
            return RedirectToAction("MyBookings", new { email = user.Email });
        }

        var activeCheckIn = booking.CheckIns.OrderByDescending(c => c.CheckInId).FirstOrDefault();
        if (activeCheckIn != null && activeCheckIn.CheckOutTime == null)
        {
            activeCheckIn.CheckOutTime = DateTime.Now;
        }
        else if (activeCheckIn == null)
        {
            _db.CheckIns.Add(new CheckIn
```


### 10. หน้า `RescheduleBooking`
#### 10.1 Controller Action (`CustomerController.RescheduleBooking(int bookingId, string newDate, string newTimeSlot, string? email)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
[HttpPost]
    public IActionResult RescheduleBooking(int bookingId, string newDate, string newTimeSlot, string? email)
    {
        var booking = _db.Bookings
            .Include(b => b.Pod)
            .Include(b => b.CheckIns)
            .FirstOrDefault(b => b.BookingId == bookingId);

        if (booking == null || booking.Status != "Confirmed")
        {
            TempData["Error"] = "ไม่พบรายการจองที่สามารถเลื่อนรอบได้";
            return RedirectToAction("MyBookings", new { email });
        }

        if (booking.Pod?.Status == "Maintenance")
        {
            TempData["Error"] = "ไม่สามารถเลื่อนรอบในห้องซ้อมนี้ได้ เนื่องจากห้องอยู่ระหว่างปิดปรับปรุง กรุณายกเลิกเพื่อคืนโควต้าแล้วจองห้องอื่นแทนครับ";
            return RedirectToAction("MyBookings", new { email });
        }

        var today = DateOnly.FromDateTime(DateTime.Today);
        var nowTime = TimeOnly.FromDateTime(DateTime.Now);

        // ห้ามเลื่อนรอบถ้าเช็กอินเข้าห้องไปแล้ว หรือเลยเวลาจบเซสชันไปแล้ว
        if (booking.CheckIns != null && booking.CheckIns.Any())
```


### 11. หน้า `CancelBooking`
#### 11.1 Controller Action (`CustomerController.CancelBooking(int bookingId, string? email)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
[HttpPost]
    public IActionResult CancelBooking(int bookingId, string? email)
    {
        var booking = _db.Bookings
            .Include(b => b.CheckIns)
            .FirstOrDefault(b => b.BookingId == bookingId);

        if (booking != null && booking.Status == "Confirmed")
        {
            var today = DateOnly.FromDateTime(DateTime.Today);
            var nowTime = TimeOnly.FromDateTime(DateTime.Now);

            if (booking.CheckIns != null && booking.CheckIns.Any())
            {
                TempData["Error"] = "ไม่สามารถยกเลิกการจองได้ เนื่องจากคุณได้เช็กอินเข้าใช้งานห้องซ้อมไปแล้วครับ";
                return RedirectToAction("MyBookings", new { email });
            }

            if (booking.BookingDate < today || (booking.BookingDate == today && booking.EndTime <= nowTime))
            {
                TempData["Error"] = "ไม่สามารถยกเลิกรายการจองที่เลยเวลาใช้งานไปแล้วได้ครับ";
                return RedirectToAction("MyBookings", new { email, tab = "history" });
            }

            booking.Status = "Cancelled";
```


### 12. หน้า `MyPackages`
#### 12.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.MemberSubscription>`

#### 12.2 Controller Action (`CustomerController.MyPackages`)
```csharp
public IActionResult MyPackages(string? email)
    {
        var user = GetCurrentUser(email);
        if (user == null) return RedirectToAction("Index", "Login");

        var subscriptions = _db.MemberSubscriptions
            .Include(ms => ms.Package)
            .Where(ms => ms.UserId == user.UserId)
            .OrderByDescending(ms => ms.SubscriptionId)
            .ToList();

        var today = DateOnly.FromDateTime(DateTime.Today);

        // STEP 1: แยก "แพ็กเกจปัจจุบัน (StartDate <= วันนี้)" กับ "แพ็กเกจรอบถัดไปที่ตั้งเวลาไว้ (StartDate > วันนี้)"
        var currentSub = subscriptions
            .Where(s => s.Status == "Active" && s.StartDate <= today)
            .OrderByDescending(s => s.SubscriptionId)
            .FirstOrDefault();

        var scheduledSub = subscriptions
            .Where(s => s.Status == "Active" && s.StartDate > today)
            .OrderByDescending(s => s.SubscriptionId)
            .FirstOrDefault();

        // STEP 2: Auto-Rollover Logic (เมื่อถึงวันสิ้นสุดรอบเดือน และมีแพ็กเกจรอบถัดไปรออยู่)
```

#### 12.3 ตัวอย่างโค้ด View (`Views/Customer/MyPackages.cshtml`)
```html
@model List<PrivateGym.Models.MemberSubscription>

@{
    ViewData["Title"] = "แพ็กเกจและสิทธิ์การใช้งาน (My Package & Quotas)";
    Layout = "~/Views/Shared/Customer/_CustomerLayout.cshtml";

    var todayDate = DateOnly.FromDateTime(DateTime.Today);
    var activeSub = Model?.FirstOrDefault(s => s.Status == "Active" && s.StartDate <= todayDate) ?? Model?.FirstOrDefault();
    var scheduledSub = ViewBag.ScheduledSub as PrivateGym.Models.MemberSubscription ?? Model?.FirstOrDefault(s => s.Status == "Active" && s.StartDate > todayDate);
    var payments = ViewBag.Payments as List<PrivateGym.Models.Payment> ?? new List<PrivateGym.Models.Payment>();
    var allPackages = ViewBag.AllPackages as List<PrivateGym.Models.Package> ?? new List<PrivateGym.Models.Package>();
    string preferredMethod = ViewBag.PreferredPaymentMethod as string ?? "PromptPay";
    bool isNextCyclePaid = ViewBag.IsNextCyclePaid != null ? (bool)ViewBag.IsNextCyclePaid : false;

    string FormatMethodThai(string? m)
    {
        if (m == "CreditCard") return "ตัดบัตรเครดิต/เดบิตอัตโนมัติ";
        if (m == "BankTransfer") return "โอนผ่านบัญชีธนาคาร";
        return "สแกน QR PromptPay";
    }

    bool isVip = activeSub?.Package?.IsVip ?? false;
    string pkgName = activeSub?.Package?.PackageName ?? "Performance Pro";
    string pkgDesc = activeSub?.Package?.Description ?? "เข้าใช้ห้องซ้อมส่วนตัวขั้นสูง พร้อมชั่วโมงโค้ชฝึกสอนตัวต่อตัว และตรวจวัดมวลกล้ามเนื้อและไขมันไม่จำกัดสาขา";
    decimal pkgPrice = activeSub?.Package?.Price ?? 8900m;
    int pkgDuration = activeSub?.Package?.DurationDays ?? 30;
    DateOnly currentEndDate = activeSub?.EndDate ?? DateOnly.FromDateTime(DateTime.Today.AddDays(30));
    DateOnly nextCycleStartDate = currentEndDate.AddDays(1);

    int remPods = activeSub?.RemainingPods ?? 0;
    int maxPods = activeSub?.Package?.PodQuota ?? 8;
    if (remPods > maxPods && maxPods > 0) maxPods = remPods;
    int usedPods = Math.Max(0, maxPods - remPods);
    int podPct = isVip ? 100 : (maxPods > 0 ? Math.Min(100, (remPods * 100) / maxPods) : 0);

```

#### 12.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Customer/MyPackages` ที่นี่)*


### 13. หน้า `TopUpQuota`
#### 13.1 Controller Action (`CustomerController.TopUpQuota(string? email, string addonType, string paymentMethod = "", string changeMode = "next_cycle", string? slipRef = "")`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
[HttpPost]
    public IActionResult TopUpQuota(string? email, string addonType, string paymentMethod = "", string changeMode = "next_cycle", string? slipRef = "")
    {
        var user = GetCurrentUser(email);
        if (user == null) return RedirectToAction("Index", "Login");

        var today = DateOnly.FromDateTime(DateTime.Today);

        // ============================================================
        // GUARD 1: ป้องกันการกดปุ่มรัวซ้ำย้ำๆ (Anti-Spam Cooldown 6 วินาที)
        // ============================================================
        var lastPayment = _db.Payments
            .Where(p => p.UserId == user.UserId && p.PaymentDate.HasValue)
            .OrderByDescending(p => p.PaymentId)
            .FirstOrDefault();

        if (lastPayment != null && lastPayment.PaymentDate.HasValue &&
            (DateTime.Now - lastPayment.PaymentDate.Value).TotalSeconds < 6)
        {
            TempData["Error"] = "ระบบกำลังประมวลผลรายการก่อนหน้า กรุณาอย่ากดปุ่มซ้ำติดกันครับ";
            return RedirectToAction("MyPackages", new { email = user.Email });
        }

        // ตรวจสอบ PaymentMethod ให้ตรงกับ ENUM('CreditCard','PromptPay','BankTransfer') ใน MySQL 100%
        string savedMethod = lastPayment?.PaymentMethod ?? "PromptPay";
```


### 14. หน้า `CancelScheduledPlan`
#### 14.1 Controller Action (`CustomerController.CancelScheduledPlan(string? email)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
[HttpPost]
    public IActionResult CancelScheduledPlan(string? email)
    {
        var user = GetCurrentUser(email);
        if (user == null) return RedirectToAction("Index", "Login");

        var today = DateOnly.FromDateTime(DateTime.Today);

        var scheduledSub = _db.MemberSubscriptions
            .Where(s => s.UserId == user.UserId && s.Status == "Active" && s.StartDate > today)
            .OrderByDescending(s => s.SubscriptionId)
            .FirstOrDefault();

        if (scheduledSub == null)
        {
            TempData["Error"] = "ไม่พบรายการเปลี่ยนแพ็กเกจล่วงหน้าที่สามารถยกเลิกได้";
            return RedirectToAction("MyPackages", new { email = user.Email });
        }

        // เช็คว่ามีบิล Pending อยู่หรือไม่ (ถ้าจ่ายเงินไปแล้ว จะไม่อนุญาตให้กดยกเลิกเอง)
        var pendingPayments = _db.Payments
            .Where(p => p.UserId == user.UserId && p.Status == "Pending")
            .ToList();

        if (!pendingPayments.Any())
```


### 15. หน้า `PayScheduledPlanNow`
#### 15.1 Controller Action (`CustomerController.PayScheduledPlanNow(string? email, string paymentMethod = "", string? slipRef = "")`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
[HttpPost]
    public IActionResult PayScheduledPlanNow(string? email, string paymentMethod = "", string? slipRef = "")
    {
        var user = GetCurrentUser(email);
        if (user == null) return RedirectToAction("Index", "Login");

        var pendingPayment = _db.Payments
            .Include(p => p.Package)
            .Where(p => p.UserId == user.UserId && p.Status == "Pending")
            .OrderByDescending(p => p.PaymentId)
            .FirstOrDefault();

        if (pendingPayment == null)
        {
            TempData["Error"] = "ไม่พบใบแจ้งหนี้รอชำระสำหรับรอบบิลถัดไป (หรือรายการนี้ชำระสำเร็จไปแล้ว)";
            return RedirectToAction("MyPackages", new { email = user.Email });
        }

        if (!string.IsNullOrWhiteSpace(paymentMethod) &&
            (paymentMethod == "CreditCard" || paymentMethod == "PromptPay" || paymentMethod == "BankTransfer"))
        {
            pendingPayment.PaymentMethod = paymentMethod;
        }

        string cleanSlip = !string.IsNullOrWhiteSpace(slipRef)
```


### 16. หน้า `UpdatePaymentMethod`
#### 16.1 Controller Action (`CustomerController.UpdatePaymentMethod(string? email, string paymentMethod)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
[HttpPost]
    public IActionResult UpdatePaymentMethod(string? email, string paymentMethod)
    {
        var user = GetCurrentUser(email);
        if (user == null) return RedirectToAction("Index", "Login");

        string validMethod = "PromptPay";
        if (paymentMethod == "CreditCard" || paymentMethod == "PromptPay" || paymentMethod == "BankTransfer")
        {
            validMethod = paymentMethod;
        }

        // อัปเดตในใบแจ้งหนี้ Pending (ถ้ามี) และรายการล่าสุดของลูกค้า
        var pendingPayment = _db.Payments
            .Where(p => p.UserId == user.UserId && p.Status == "Pending")
            .OrderByDescending(p => p.PaymentId)
            .FirstOrDefault();

        if (pendingPayment != null)
        {
            pendingPayment.PaymentMethod = validMethod;
        }

        var latestPayment = _db.Payments
            .Where(p => p.UserId == user.UserId)
```


### 17. หน้า `ServiceHistory`
#### 17.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.Booking>`

#### 17.2 Controller Action (`CustomerController.ServiceHistory`)
```csharp
public IActionResult ServiceHistory(string? email, string? filter = "all")
    {
        var user = GetCurrentUser(email);
        if (user == null) return RedirectToAction("Index", "Login");

        SyncExpiredCheckIns(user.UserId);

        var todayDate = DateOnly.FromDateTime(DateTime.Today);
        var nowTime = TimeOnly.FromDateTime(DateTime.Now);

        var allUserBookings = _db.Bookings
            .Include(b => b.Pod)
                .ThenInclude(p => p.Branch)
            .Include(b => b.Trainer)
                .ThenInclude(t => t!.User)
            .Include(b => b.CheckIns)
            .Where(b => b.UserId == user.UserId)
            .OrderByDescending(b => b.BookingDate)
            .ThenByDescending(b => b.StartTime)
            .ToList();

        // กรองเฉพาะรายการที่เป็นประวัติแล้วจริงๆ (เช็กอินแล้ว / เสร็จสิ้นแล้ว / ยกเลิกแล้ว / เลยเวลาแล้วไม่ได้เข้าใช้งาน)
        var historyBookings = allUserBookings
            .Where(b =>
                b.Status == "Completed" ||
```

#### 17.3 ตัวอย่างโค้ด View (`Views/Customer/ServiceHistory.cshtml`)
```html
@model List<PrivateGym.Models.Booking>

@{
    ViewData["Title"] = "ประวัติการใช้บริการ";
    Layout = "~/Views/Shared/Customer/_CustomerLayout.cshtml";

    var allItems = Model ?? new List<PrivateGym.Models.Booking>();
    var todayDate = DateOnly.FromDateTime(DateTime.Today);
    var nowTime = TimeOnly.FromDateTime(DateTime.Now);
    string currentFilter = (ViewBag.Filter as string ?? "all").ToLower();
    var workoutLogsByBooking = ViewBag.WorkoutLogsByBooking as Dictionary<int, Dictionary<string, string>>
                               ?? new Dictionary<int, Dictionary<string, string>>();

    bool IsExpired(PrivateGym.Models.Booking b) =>
        b.BookingDate < todayDate || (b.BookingDate == todayDate && b.EndTime <= nowTime);

    bool HasCheckedIn(PrivateGym.Models.Booking b) =>
        b.CheckIns != null && b.CheckIns.Any();

    string FormatShortThaiDate(DateOnly d)
    {
        string[] months = { "", "ม.ค.", "ก.พ.", "มี.ค.", "เม.ย.", "พ.ค.", "มิ.ย.", "ก.ค.", "ส.ค.", "ก.ย.", "ต.ค.", "พ.ย.", "ธ.ค." };
        return $"{d.Day} {months[d.Month]} {d.Year}";
    }

    // นับเฉพาะเซสชันที่เข้าฝึกซ้อมจริง (Completed หรือมีการเช็กอินเข้าห้องจริง) ไม่นับรวมรายการที่ไม่ได้เข้าใช้งาน (No-Show)
    var attendedSessions = allItems
        .Where(b => b.Status == "Completed" || (b.Status == "Confirmed" && HasCheckedIn(b)))
        .ToList();

    var noShowSessions = allItems
        .Where(b => b.Status == "Confirmed" && IsExpired(b) && !HasCheckedIn(b))
        .ToList();

    int totalAttendedCount = attendedSessions.Count;
```

#### 17.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Customer/ServiceHistory` ที่นี่)*


### 18. หน้า `Support`
#### 18.1 ViewModel / Model ที่ใช้
- `@model PrivateGym.Models.User`

#### 18.2 Controller Action (`CustomerController.Support`)
```csharp
public IActionResult Support(string? email)
    {
        var user = GetCurrentUser(email);
        if (user == null) return RedirectToAction("Index", "Login");

        var todayForSub = DateOnly.FromDateTime(DateTime.Today);
        var sub = user.MemberSubscriptions
            .Where(s => s.Status == "Active" && s.StartDate <= todayForSub)
            .OrderByDescending(s => s.SubscriptionId)
            .FirstOrDefault()
            ?? user.MemberSubscriptions.FirstOrDefault(s => s.Status == "Active");
        SetCommonViewBag(user, sub);
        ViewBag.Branches = _db.Branches.ToList();

        return View(user);
    }

    // ================================================================
    // HELPER FUNCTIONS (เข้าใจง่าย ไม่ซับซ้อน)
    // ================================================================
    private void EnsureTrainersSeeded(int defaultBranchId)
    {
        Csi402dbContext.EnsureAllBranchesPodsAndTrainersSeeded(_db);
    }

```

#### 18.3 ตัวอย่างโค้ด View (`Views/Customer/Support.cshtml`)
```html
@model PrivateGym.Models.User
@using PrivateGym.Models

@{
    ViewData["Title"] = "ติดต่อสอบถาม";
    Layout = "~/Views/Shared/Customer/_CustomerLayout.cshtml";
    var branches = ViewBag.Branches as List<Branch> ?? new List<Branch>();
    string homeBranchName = Model?.HomeBranch?.BranchName ?? "สาขาทองหล่อ";
}

<style>
    .sp-wrap {
        width: 100%;
        max-width: 100%;
    }

    /* Top Direct Contact Strip (3 Cards) */
    .sp-contact-strip {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        gap: 12px;
        margin-bottom: 20px;
    }

    .sp-channel-card {
        background: #121216;
        border: 1px solid #24242c;
        border-radius: 14px;
        padding: 16px 18px;
        display: flex;
        align-items: center;
        gap: 14px;
        text-decoration: none;
        transition: border-color 0.2s ease, background 0.2s ease;
    }
```

#### 18.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Customer/Support` ที่นี่)*


### 19. หน้า `Profile`
#### 19.1 ViewModel / Model ที่ใช้
- `@model PrivateGym.Models.User`

#### 19.2 Controller Action (`CustomerController.Profile`)
```csharp
public IActionResult Profile(string? email)
    {
        return RedirectToAction("EditProfile", new { email });
    }

    public IActionResult Settings(string? email)
    {
        return RedirectToAction("EditProfile", new { email });
    }

    // POST: /Customer/DeleteAccount
    [HttpPost]
    public IActionResult DeleteAccount(int userId)
    {
        var user = _db.Users.Find(userId);
        if (user != null)
        {
            user.Status = "Suspended";
            _db.SaveChanges();
        }
        return RedirectToAction("Index", "Login");
    }
}

```

#### 19.3 ตัวอย่างโค้ด View (`Views/Customer/Profile.cshtml`)
```html
@model PrivateGym.Models.User
@{
    ViewData["Title"] = "My profile";
    Layout = "~/Views/Shared/Customer/_CustomerLayout.cshtml";
    string username = !string.IsNullOrEmpty(Model.Email) ? Model.Email.Split('@')[0] : "member";
    string initialChar = !string.IsNullOrEmpty(Model.FullName) ? Model.FullName.TrimStart("คุณ".ToCharArray()).Trim().FirstOrDefault().ToString() : "P";
}

<div class="pg-app-container">
    <!-- Top Bar: My profile, Fire Streak, Settings Gear -->
    <header class="pg-app-header">
        <h1 class="pg-app-title">My profile</h1>
        <div class="pg-header-actions">
            <div class="pg-streak-badge" title="Daily Workout Streak">
                <svg width="15" height="15" viewBox="0 0 24 24" fill="#f59e0b" stroke="#f59e0b" stroke-width="1">
                    <path d="M8.5 14.5A2.5 2.5 0 0 0 11 12c0-1.38-.5-2-1-3-1.072-2.143-.224-4.054 2-6 .5 2.5 2 4.9 4 6.5 2 1.6 3 3.5 3 5.5a7 7 0 1 1-14 0c0-1.153.433-2.294 1-3a2.5 2.5 0 0 0 2.5 2.5z"></path>
                </svg>
                <span>5</span>
            </div>
            <a asp-controller="Customer" asp-action="Settings" asp-route-email="@Model.Email" class="pg-icon-circle-btn" aria-label="Settings" title="Settings">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <circle cx="12" cy="12" r="3"></circle>
                    <path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1 0 2.83 2 2 0 0 1-2.83 0l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-2 2 2 2 0 0 1-2-2v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83 0 2 2 0 0 1 0-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1-2-2 2 2 0 0 1 2-2h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 0-2.83 2 2 0 0 1 2.83 0l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 2-2 2 2 0 0 1 2 2v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 0 2 2 0 0 1 0 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 2 2 2 2 0 0 1-2 2h-.09a1.65 1.65 0 0 0-1.51 1z"></path>
                </svg>
            </a>
            <button type="button" class="btn text-white p-2 border-0" onclick="openSidebar()" aria-label="Open Menu">
                <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
                    <line x1="3" y1="12" x2="21" y2="12"></line>
                    <line x1="3" y1="6" x2="21" y2="6"></line>
                    <line x1="3" y1="18" x2="21" y2="18"></line>
                </svg>
            </button>
        </div>
    </header>

```

#### 19.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Customer/Profile` ที่นี่)*


### 20. หน้า `Settings`
#### 20.1 ViewModel / Model ที่ใช้
- `@model PrivateGym.Models.User`

#### 20.2 Controller Action (`CustomerController.Settings`)
```csharp
public IActionResult Settings(string? email)
    {
        return RedirectToAction("EditProfile", new { email });
    }

    // POST: /Customer/DeleteAccount
    [HttpPost]
    public IActionResult DeleteAccount(int userId)
    {
        var user = _db.Users.Find(userId);
        if (user != null)
        {
            user.Status = "Suspended";
            _db.SaveChanges();
        }
        return RedirectToAction("Index", "Login");
    }
}

```

#### 20.3 ตัวอย่างโค้ด View (`Views/Customer/Settings.cshtml`)
```html
@model PrivateGym.Models.User
@{
    ViewData["Title"] = "Settings";
    Layout = "~/Views/Shared/Customer/_CustomerLayout.cshtml";
    string username = !string.IsNullOrEmpty(Model.Email) ? Model.Email.Split('@')[0] : "member";
    string initialChar = !string.IsNullOrEmpty(Model.FullName) ? Model.FullName.TrimStart("คุณ".ToCharArray()).Trim().FirstOrDefault().ToString() : "P";
}

<div class="pg-app-container">
    <!-- Header: Back Arrow, Centered "Settings", Right Hamburger -->
    <header class="pg-app-header">
        <a asp-controller="Customer" asp-action="Profile" asp-route-email="@Model.Email" class="pg-back-btn" aria-label="Go Back">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
                <line x1="19" y1="12" x2="5" y2="12"></line>
                <polyline points="12 19 5 12 12 5"></polyline>
            </svg>
        </a>
        <h1 class="pg-app-header-center">Settings</h1>
        <button type="button" class="btn text-white p-2 border-0" id="settingsBurgerBtn" onclick="openSidebar()" aria-label="Open Menu">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
                <line x1="3" y1="12" x2="21" y2="12"></line>
                <line x1="3" y1="6" x2="21" y2="6"></line>
                <line x1="3" y1="18" x2="21" y2="18"></line>
            </svg>
        </button>
    </header>

    <!-- Mini Profile Card: Avatar + Name + @username + Chevron > -->
    <a asp-controller="Customer" asp-action="EditProfile" asp-route-email="@Model.Email" class="pg-user-mini-card">
        <img src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=160&q=80" 
             alt="@Model.FullName" 
             class="pg-mini-avatar" 
             onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';" />
        <div class="pg-mini-avatar d-flex align-items-center justify-content-center text-white fw-bold bg-dark" style="display: none !important;">
            @initialChar
```

#### 20.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Customer/Settings` ที่นี่)*


### 21. หน้า `DeleteAccount`
#### 21.1 Controller Action (`CustomerController.DeleteAccount(int userId)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
[HttpPost]
    public IActionResult DeleteAccount(int userId)
    {
        var user = _db.Users.Find(userId);
        if (user != null)
        {
            user.Status = "Suspended";
            _db.SaveChanges();
        }
        return RedirectToAction("Index", "Login");
    }
}

```



### Staff Portal (`StaffController`)

### 1. หน้า `Index`
#### 1.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.Booking>`

#### 1.2 Controller Action (`StaffController.Index`)
```csharp
public IActionResult Index(string? email, string? tab = "today", string? search = "", int? branchId = null)
    {
        EnsureStaffSeeded();
        Csi402dbContext.EnsureAllBranchesPodsAndTrainersSeeded(_db);
        var staffUser = GetCurrentStaff(email);
        SetStaffViewBag(staffUser);

        SyncExpiredCheckInsAll();

        var today = DateOnly.FromDateTime(DateTime.Today);
        var nowTime = TimeOnly.FromDateTime(DateTime.Now);

        var branches = _db.Branches
            .Include(b => b.Pods)
            .OrderByDescending(b => b.Pods.Count)
            .ThenBy(b => b.BranchId)
            .ToList();

        int selectedBranchId = (branchId.HasValue && branches.Any(b => b.BranchId == branchId.Value))
            ? branchId.Value
            : 0; // 0 = ทุกสาขา

        var podsQuery = _db.Pods.Include(p => p.Branch).AsQueryable();
        if (selectedBranchId > 0)
        {
```

#### 1.3 ตัวอย่างโค้ด View (`Views/Staff/Index.cshtml`)
```html
@model List<PrivateGym.Models.Booking>
@using PrivateGym.Models
@{
    Layout = "~/Views/Shared/Staff/_StaffLayout.cshtml";
    ViewData["Title"] = "หน้างานและเช็กอิน (Operations Desk)";
    ViewData["ActiveMenu"] = "Dashboard";

    string staffEmail = ViewBag.Email ?? "staff@privategym.club";
    string currentTab = ViewBag.Tab ?? "today";
    string search = ViewBag.Search ?? "";

    var branches = ViewBag.Branches as List<Branch> ?? new List<Branch>();
    int selectedBranchId = ViewBag.SelectedBranchId != null ? (int)ViewBag.SelectedBranchId : 0;
    var pods = ViewBag.Pods as List<Pod> ?? new List<Pod>();
    var todayBookings = ViewBag.TodayBookings as List<Booking> ?? new List<Booking>();
    var slotLocks = ViewBag.SlotLocks as List<Booking> ?? new List<Booking>();
    var maintenanceLogs = ViewBag.MaintenanceLogs as List<Dictionary<string, string>> ?? new List<Dictionary<string, string>>();
    var handoverNotes = ViewBag.HandoverNotes as List<Dictionary<string, string>> ?? new List<Dictionary<string, string>>();

    int todayCount = ViewBag.TodayCount ?? 0;
    int todayTotalCount = ViewBag.TodayTotalCount ?? 0;
    int todayCheckedInCount = ViewBag.TodayCheckedInCount ?? 0;
    int inRoomCount = ViewBag.InRoomCount ?? 0;
    int upcomingCount = ViewBag.UpcomingCount ?? 0;
    int availablePods = ViewBag.AvailablePods ?? 0;
    int maintenancePods = ViewBag.MaintenancePods ?? 0;
    int totalPods = ViewBag.TotalPods ?? 0;

    int checkInPct = todayTotalCount > 0 ? (int)Math.Round(todayCheckedInCount * 100.0 / todayTotalCount) : 0;
    int occupancyPct = totalPods > 0 ? (int)Math.Round(inRoomCount * 100.0 / totalPods) : 0;
    int readyPct = totalPods > 0 ? (int)Math.Round(availablePods * 100.0 / totalPods) : 0;
    int queuePct = upcomingCount > 0 ? (int)Math.Round(todayCount * 100.0 / upcomingCount) : 0;

    var nowTime = TimeOnly.FromDateTime(DateTime.Now);
    var selectedBranchObj = branches.FirstOrDefault(b => b.BranchId == selectedBranchId);
```

#### 1.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Staff/Index` ที่นี่)*


### 2. หน้า `AddHandoverNote`
#### 2.1 Controller Action (`StaffController.AddHandoverNote(string note, string? email, string? tab, int? branchId)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult AddHandoverNote(string note, string? email, string? tab, int? branchId)
    {
        EnsureStaffSeeded();
        var staffUser = GetCurrentStaff(email);
        if (!string.IsNullOrWhiteSpace(note))
        {
            AppendHandoverNote(note.Trim(), staffUser?.FullName ?? "พนักงานสาขา");
            TempData["SuccessMsg"] = "บันทึกข้อความส่งเวรเรียบร้อยแล้ว";
        }
        return RedirectToAction("Index", new { email = staffUser?.Email ?? email, tab = tab ?? "today", branchId });
    }

    // POST: /Staff/CheckInMember (พนักงานกดเช็กอินเข้าห้องซ้อมให้สมาชิกหน้าเคาน์เตอร์)
    // กดเช็กอินให้สมาชิกเข้าใช้งานห้อง Pod หน้าเคาน์เตอร์ (สร้างแถวใน CheckIns)
    [HttpPost]
    public IActionResult CheckInMember(int bookingId, string? email)
    {
        var booking = _db.Bookings
            .Include(b => b.User)
            .Include(b => b.Pod)
            .Include(b => b.CheckIns)
            .FirstOrDefault(b => b.BookingId == bookingId && b.Status == "Confirmed");

        if (booking == null)
        {
```


### 3. หน้า `CheckInMember`
#### 3.1 Controller Action (`StaffController.CheckInMember(int bookingId, string? email)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
[HttpPost]
    public IActionResult CheckInMember(int bookingId, string? email)
    {
        var booking = _db.Bookings
            .Include(b => b.User)
            .Include(b => b.Pod)
            .Include(b => b.CheckIns)
            .FirstOrDefault(b => b.BookingId == bookingId && b.Status == "Confirmed");

        if (booking == null)
        {
            TempData["Error"] = "ไม่พบรายการจองที่สามารถเช็กอินได้";
            return RedirectToAction("Index", new { email });
        }

        if (!booking.CheckIns.Any())
        {
            _db.CheckIns.Add(new CheckIn
            {
                BookingId = booking.BookingId,
                UserId = booking.UserId,
                CheckInTime = DateTime.Now,
                AccessMethod = "QR_Code"
            });
            _db.SaveChanges();
```


### 4. หน้า `CheckOutMember`
#### 4.1 Controller Action (`StaffController.CheckOutMember(int bookingId, string? email)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
[HttpPost]
    public IActionResult CheckOutMember(int bookingId, string? email)
    {
        var booking = _db.Bookings
            .Include(b => b.User)
            .Include(b => b.Pod)
            .Include(b => b.CheckIns)
            .FirstOrDefault(b => b.BookingId == bookingId);

        if (booking == null)
        {
            TempData["Error"] = "ไม่พบรายการจองที่ต้องการเช็กเอาต์";
            return RedirectToAction("Index", new { email });
        }

        var ci = booking.CheckIns.OrderByDescending(c => c.CheckInId).FirstOrDefault();
        if (ci != null && ci.CheckOutTime == null)
        {
            ci.CheckOutTime = DateTime.Now;
        }
        else if (ci == null)
        {
            _db.CheckIns.Add(new CheckIn
            {
                BookingId = booking.BookingId,
```


### 5. หน้า `Pods`
#### 5.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.Pod>`

#### 5.2 Controller Action (`StaffController.Pods`)
```csharp
public IActionResult Pods(string? email)
    {
        EnsureStaffSeeded();
        Csi402dbContext.EnsureAllBranchesPodsAndTrainersSeeded(_db);
        var staffUser = GetCurrentStaff(email);
        SetStaffViewBag(staffUser);

        var today = DateOnly.FromDateTime(DateTime.Today);
        var nowTime = TimeOnly.FromDateTime(DateTime.Now);

        var pods = _db.Pods
            .Include(p => p.Branch)
            .OrderBy(p => p.PodId)
            .ToList();

        var todayBookings = _db.Bookings
            .Include(b => b.User)
            .Include(b => b.CheckIns)
            .Where(b => b.BookingDate == today && b.Status == "Confirmed" && b.EndTime > nowTime)
            .OrderBy(b => b.StartTime)
            .ToList();

        var slotLocks = _db.Bookings
            .Include(b => b.User)
            .Where(b => b.BookingDate >= today && b.Status == "Confirmed" && b.User != null && (b.User.Role == null || b.User.Role.RoleName != "Member"))
```

#### 5.3 ตัวอย่างโค้ด View (`Views/Staff/Pods.cshtml`)
```html
@model List<PrivateGym.Models.Pod>
@using PrivateGym.Models

@{
    ViewData["Title"] = "สถานะห้องซ้อม Pod";
    Layout = "~/Views/Shared/Staff/_StaffLayout.cshtml";

    var pods = Model ?? new List<Pod>();
    var todayBookings = ViewBag.TodayBookings as List<Booking> ?? new List<Booking>();
    var slotLocks = ViewBag.SlotLocks as List<Booking> ?? new List<Booking>();
    var maintenanceLogs = ViewBag.MaintenanceLogs as List<Dictionary<string, string>> ?? new List<Dictionary<string, string>>();
    var nowTime = TimeOnly.FromDateTime(DateTime.Now);
    var todayStr = DateOnly.FromDateTime(DateTime.Today).ToString("yyyy-MM-dd");

    var podStatuses = pods.Select(pod =>
    {
        bool isMaint = pod.Status == "Maintenance";
        var podLocks = slotLocks.Where(l => l.PodId == pod.PodId).ToList();
        var currentSession = todayBookings.FirstOrDefault(b =>
            b.PodId == pod.PodId &&
            b.User != null && b.User.RoleId == 4 &&
            ((b.CheckIns != null && b.CheckIns.Any()) || (b.StartTime <= nowTime && b.EndTime > nowTime)));
        var nextSession = todayBookings.FirstOrDefault(b =>
            b.PodId == pod.PodId && b.User != null && b.User.RoleId == 4 && b.StartTime > nowTime);
        string statusKey = isMaint ? "maintenance" : (currentSession != null ? "occupied" : "ready");

        return new
        {
            Pod = pod,
            IsMaint = isMaint,
            Locks = podLocks,
            CurrentSession = currentSession,
            NextSession = nextSession,
            StatusKey = statusKey,
            BranchName = pod.Branch?.BranchName ?? "สาขาหลัก"
```

#### 5.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Staff/Pods` ที่นี่)*


### 6. หน้า `LockPodSlot`
#### 6.1 Controller Action (`StaffController.LockPodSlot(int podId, string date, string startTime, string? reason, string? email)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
[HttpPost]
    public IActionResult LockPodSlot(int podId, string date, string startTime, string? reason, string? email)
    {
        EnsureStaffSeeded();
        var staffUser = GetCurrentStaff(email);
        var pod = _db.Pods.FirstOrDefault(p => p.PodId == podId);
        if (staffUser != null && pod != null &&
            DateOnly.TryParse(date, out var lockDate) &&
            TimeOnly.TryParse(startTime, out var slotStart))
        {
            var slotEnd = slotStart.AddMinutes(75);
            bool alreadyLockedOrBooked = _db.Bookings.Any(b =>
                b.PodId == podId &&
                b.BookingDate == lockDate &&
                b.StartTime == slotStart &&
                b.Status == "Confirmed");

            if (alreadyLockedOrBooked)
            {
                TempData["Error"] = $"ห้อง {pod.PodName} รอบ {slotStart:HH:mm} น. วันที่ {lockDate:dd/MM/yyyy} มีคิวจองหรือถูกล็อกไว้อยู่แล้ว";
            }
            else
            {
                string cleanReason = string.IsNullOrWhiteSpace(reason) ? "ปิดปรับปรุงและตรวจเช็กห้องตามรอบ" : reason.Trim();
                _db.Bookings.Add(new Booking
```


### 7. หน้า `UnlockPodSlot`
#### 7.1 Controller Action (`StaffController.UnlockPodSlot(int bookingId, string? email)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
[HttpPost]
    public IActionResult UnlockPodSlot(int bookingId, string? email)
    {
        var staffUser = GetCurrentStaff(email);
        var lockBooking = _db.Bookings.Include(b => b.Pod).FirstOrDefault(b => b.BookingId == bookingId);
        if (lockBooking != null)
        {
            lockBooking.Status = "Cancelled";
            _db.SaveChanges();
            AppendMaintenanceLog(
                lockBooking.Pod?.PodName ?? $"Pod #{lockBooking.PodId}",
                "เปิดให้บริการรอบเวลา",
                $"{lockBooking.BookingDate:dd/MM/yyyy} ({lockBooking.StartTime:HH:mm}-{lockBooking.EndTime:HH:mm})",
                "ยกเลิกการปิดปรับปรุงรอบเวลา (พร้อมให้สมาชิกจอง)",
                staffUser?.FullName ?? "พนักงานสาขา"
            );
            TempData["Success"] = $"เปิดให้บริการรอบ {lockBooking.StartTime:HH:mm} น. ของห้อง {lockBooking.Pod?.PodName} เรียบร้อยแล้ว";
        }
        return RedirectToAction("Pods", new { email });
    }

    // สลับสถานะห้องซ้อม Pod (Available <-> Maintenance) ซิงค์กับหน้า Admin และ Customer ทันที
    [HttpPost]
    public IActionResult TogglePodStatus(int podId, string? reason, string? email)
    {
```


### 8. หน้า `TogglePodStatus`
#### 8.1 Controller Action (`StaffController.TogglePodStatus(int podId, string? reason, string? email)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
[HttpPost]
    public IActionResult TogglePodStatus(int podId, string? reason, string? email)
    {
        var staffUser = GetCurrentStaff(email);
        var pod = _db.Pods.FirstOrDefault(p => p.PodId == podId);
        if (pod != null)
        {
            pod.Status = pod.Status == "Available" ? "Maintenance" : "Available";
            _db.SaveChanges();
            string statusText = pod.Status == "Available" ? "พร้อมใช้งาน (Available)" : "ปิดปรับปรุง (Maintenance)";
            string actionLabel = pod.Status == "Available" ? "เปิดให้บริการทั้งห้อง" : "ปิดปรับปรุงทั้งห้อง";
            string cleanReason = string.IsNullOrWhiteSpace(reason)
                ? (pod.Status == "Available" ? "เปิดให้บริการห้องตามปกติ" : "ปิดปรับปรุงห้องทั้งวัน")
                : reason.Trim();

            AppendMaintenanceLog(
                pod.PodName,
                actionLabel,
                "ทั้งวัน",
                cleanReason,
                staffUser?.FullName ?? "พนักงานสาขา"
            );
            TempData["Success"] = $"เปลี่ยนสถานะห้อง {pod.PodName} เป็น {statusText} เรียบร้อยแล้ว";
        }
        return RedirectToAction("Pods", new { email });
```


### 9. หน้า `Members`
#### 9.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.User>`

#### 9.2 Controller Action (`StaffController.Members`)
```csharp
public IActionResult Members(string? email, string? search = "")
    {
        EnsureStaffSeeded();
        var staffUser = GetCurrentStaff(email);
        SetStaffViewBag(staffUser);

        var members = _db.Users
            .Include(u => u.HomeBranch)
            .Include(u => u.MemberSubscriptions)
                .ThenInclude(ms => ms.Package)
            .Where(u => (u.Role != null && u.Role.RoleName == "Member"))
            .OrderByDescending(u => u.UserId)
            .ToList();

        if (!string.IsNullOrWhiteSpace(search))
        {
            string q = search.Trim().ToLower();
            members = members.Where(u =>
                (u.FullName?.ToLower().Contains(q) ?? false) ||
                (u.Email?.ToLower().Contains(q) ?? false) ||
                (u.Phone?.ToLower().Contains(q) ?? false)
            ).ToList();
        }

        ViewBag.Search = search ?? "";
```

#### 9.3 ตัวอย่างโค้ด View (`Views/Staff/Members.cshtml`)
```html
@model List<PrivateGym.Models.User>

@{
    ViewData["Title"] = "รายชื่อสมาชิก";
    Layout = "~/Views/Shared/Staff/_StaffLayout.cshtml";

    var members = Model ?? new List<PrivateGym.Models.User>();
    string search = ViewBag.Search as string ?? "";
    var today = DateOnly.FromDateTime(DateTime.Today);
}

<main class="cd-content">
    <!-- Mobile Top Bar -->
    <div class="pg-m-topbar d-flex d-lg-none">
        <a asp-controller="Staff" asp-action="Index" asp-route-email="@ViewBag.Email" class="pg-m-topbar-logo-left">
            <img src="~/images/logo.png" alt="PrivateGym" />
        </a>
        <span class="pg-m-topbar-center">รายชื่อสมาชิก</span>
        <div class="pg-m-topbar-right">
            <button type="button" class="btn text-white p-1 border-0" onclick="openStaffSidebar()" aria-label="เปิดเมนู">
                <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
                    <line x1="3" y1="12" x2="21" y2="12"></line>
                    <line x1="3" y1="6" x2="21" y2="6"></line>
                    <line x1="3" y1="18" x2="21" y2="18"></line>
                </svg>
            </button>
        </div>
    </div>

    <div class="d-flex flex-wrap justify-content-between align-items-center gap-3 mb-3">
        <div>
            <h1 class="cd-page-title d-none d-lg-block" style="margin-bottom: 4px;">ฐานข้อมูลสมาชิกประจำสาขา</h1>
            <p class="cd-page-subtext mb-0">ตรวจสอบสถานะสมาชิก แพ็กเกจปัจจุบัน และโควต้าคงเหลือของลูกค้า</p>
        </div>

```

#### 9.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Staff/Members` ที่นี่)*


### 10. หน้า `History`
#### 10.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.Booking>`

#### 10.2 Controller Action (`StaffController.History`)
```csharp
public IActionResult History(string? email)
    {
        EnsureStaffSeeded();
        var staffUser = GetCurrentStaff(email);
        SetStaffViewBag(staffUser);

        SyncExpiredCheckInsAll();

        var today = DateOnly.FromDateTime(DateTime.Today);
        var nowTime = TimeOnly.FromDateTime(DateTime.Now);

        var pastBookings = _db.Bookings
            .Include(b => b.User)
            .Include(b => b.Pod)
                .ThenInclude(p => p.Branch)
            .Include(b => b.CheckIns)
            .OrderByDescending(b => b.BookingDate)
            .ThenByDescending(b => b.StartTime)
            .ToList()
            .Where(b =>
                b.User != null && (b.User.Role != null && b.User.Role.RoleName == "Member") &&
                (b.Status == "Completed" ||
                 b.Status == "Cancelled" ||
                 (b.CheckIns != null && b.CheckIns.Any()) ||
                 b.BookingDate < today ||
```

#### 10.3 ตัวอย่างโค้ด View (`Views/Staff/History.cshtml`)
```html
@model List<PrivateGym.Models.Booking>

@{
    ViewData["Title"] = "ประวัติเข้า-ออกสาขา";
    Layout = "~/Views/Shared/Staff/_StaffLayout.cshtml";

    var list = Model ?? new List<PrivateGym.Models.Booking>();
}

<main class="cd-content">
    <!-- Mobile Top Bar -->
    <div class="pg-m-topbar d-flex d-lg-none">
        <a asp-controller="Staff" asp-action="Index" asp-route-email="@ViewBag.Email" class="pg-m-topbar-logo-left">
            <img src="~/images/logo.png" alt="PrivateGym" />
        </a>
        <span class="pg-m-topbar-center">ประวัติเข้า-ออกสาขา</span>
        <div class="pg-m-topbar-right">
            <button type="button" class="btn text-white p-1 border-0" onclick="openStaffSidebar()" aria-label="เปิดเมนู">
                <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
                    <line x1="3" y1="12" x2="21" y2="12"></line>
                    <line x1="3" y1="6" x2="21" y2="6"></line>
                    <line x1="3" y1="18" x2="21" y2="18"></line>
                </svg>
            </button>
        </div>
    </div>

    <div class="cd-page-header d-none d-lg-flex" style="margin-bottom: 18px;">
        <div>
            <h1 class="cd-page-title">บันทึกการเข้า-ออกสาขาย้อนหลัง</h1>
            <p class="cd-page-subtext">ประวัติการเช็กอินเข้าห้องซ้อม เวลาเข้า-ออกจริง และรายการที่สมาชิกไม่ได้เข้าใช้งาน</p>
        </div>
    </div>

    <div class="st-table-card">
```

#### 10.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Staff/History` ที่นี่)*


### 11. หน้า `Schedule`
#### 11.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.Booking>`

#### 11.2 Controller Action (`StaffController.Schedule`)
```csharp
[HttpGet]
    public IActionResult Schedule(string? date, string? viewMode, int? branchId, string? email)
    {
        EnsureStaffSeeded();
        SyncExpiredCheckInsAll();
        Csi402dbContext.EnsureAllBranchesPodsAndTrainersSeeded(_db);

        var staff = GetCurrentStaff(email);
        SetStaffViewBag(staff);

        DateOnly selectedDate = DateOnly.TryParse(date, out var parsed)
            ? parsed
            : DateOnly.FromDateTime(DateTime.Today);

        string resolvedMode = string.Equals(viewMode, "trainer", StringComparison.OrdinalIgnoreCase)
            ? "trainer"
            : "pod";

        var allPodCounts = _db.Pods
            .GroupBy(p => p.BranchId)
            .Select(g => new { BranchId = g.Key, Count = g.Count() })
            .ToDictionary(x => x.BranchId, x => x.Count);

        var branches = _db.Branches
            .ToList()
```

#### 11.3 ตัวอย่างโค้ด View (`Views/Staff/Schedule.cshtml`)
```html
@model List<PrivateGym.Models.Booking>
@using PrivateGym.Models

@{
    ViewData["Title"] = "ตารางการใช้ห้อง (Schedule)";
    Layout = "~/Views/Shared/Staff/_StaffLayout.cshtml";

    var bookings = Model ?? new List<Booking>();
    var pods = ViewBag.Pods as List<Pod> ?? new List<Pod>();
    var trainers = ViewBag.Trainers as List<Trainer> ?? new List<Trainer>();
    var branches = ViewBag.Branches as List<Branch> ?? new List<Branch>();
    var branchPodCounts = ViewBag.BranchPodCounts as Dictionary<int, int> ?? new Dictionary<int, int>();
    int totalAllPods = ViewBag.TotalAllPods is int tap ? tap : 0;
    int selectedBranchId = ViewBag.SelectedBranchId is int sb ? sb : 0;
    var selectedDate = ViewBag.SelectedDate is DateOnly sd ? sd : DateOnly.FromDateTime(DateTime.Today);
    var today = DateOnly.FromDateTime(DateTime.Today);
    var nowTime = TimeOnly.FromDateTime(DateTime.Now);
    string viewMode = ViewBag.ViewMode as string ?? "pod";

    var slots = new[]
    {
        new { Code = "SLOT 01", Start = "08:00", End = "09:15", StartTime = new TimeOnly(8, 0),  EndTime = new TimeOnly(9, 15),  IsPeak = false },
        new { Code = "SLOT 02", Start = "09:30", End = "10:45", StartTime = new TimeOnly(9, 30), EndTime = new TimeOnly(10, 45), IsPeak = false },
        new { Code = "SLOT 03", Start = "11:00", End = "12:15", StartTime = new TimeOnly(11, 0), EndTime = new TimeOnly(12, 15), IsPeak = false },
        new { Code = "SLOT 04", Start = "14:00", End = "15:15", StartTime = new TimeOnly(14, 0), EndTime = new TimeOnly(15, 15), IsPeak = false },
        new { Code = "SLOT 05", Start = "18:00", End = "19:15", StartTime = new TimeOnly(18, 0), EndTime = new TimeOnly(19, 15), IsPeak = true },
        new { Code = "SLOT 06", Start = "19:30", End = "20:45", StartTime = new TimeOnly(19, 30), EndTime = new TimeOnly(20, 45), IsPeak = true }
    };

    int totalCapacitySlots = pods.Count * slots.Length;
    int bookedSlotsCount = bookings.Count;
    int availableSlotsCount = Math.Max(0, totalCapacitySlots - bookedSlotsCount);
    double occupancyPct = totalCapacitySlots > 0 ? Math.Round((double)bookedSlotsCount * 100.0 / totalCapacitySlots, 1) : 0;

    int checkedInOrCompleted = bookings.Count(b => b.Status == "Completed" || (b.CheckIns != null && b.CheckIns.Any()));
```

#### 11.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Staff/Schedule` ที่นี่)*



### Trainer Portal (`TrainerController`)

### 1. หน้า `Index`
#### 1.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.Booking>`

#### 1.2 Controller Action (`TrainerController.Index`)
```csharp
public IActionResult Index(string? email, int? selectedBookingId = null)
    {
        EnsureTrainersSeeded();
        var trainer = GetCurrentTrainer(email);
        if (trainer == null) return RedirectToAction("Index", "Login");

        SyncExpiredCheckInsForTrainer(trainer.TrainerId);
        SetTrainerViewBag(trainer);

        var today = DateOnly.FromDateTime(DateTime.Today);
        var nowTime = TimeOnly.FromDateTime(DateTime.Now);

        var allBookings = _db.Bookings
            .Include(b => b.User)
                .ThenInclude(u => u!.HomeBranch)
            .Include(b => b.User)
                .ThenInclude(u => u!.MemberSubscriptions)
                    .ThenInclude(ms => ms.Package)
            .Include(b => b.Pod)
                .ThenInclude(p => p!.Branch)
            .Include(b => b.CheckIns)
            .Where(b => b.TrainerId == trainer.TrainerId)
            .OrderBy(b => b.BookingDate)
            .ThenBy(b => b.StartTime)
            .ToList();
```

#### 1.3 ตัวอย่างโค้ด View (`Views/Trainer/Index.cshtml`)
```html
@model List<PrivateGym.Models.Booking>
@using PrivateGym.Models
@{
    Layout = "~/Views/Shared/Trainer/_TrainerLayout.cshtml";
    ViewData["Title"] = "แดชบอร์ดและบันทึกการฝึกสอน";

    string trainerEmail = ViewBag.Email ?? "alex@privategym.club";
    var todaySchedule = ViewBag.TodaySchedule as List<Booking> ?? new List<Booking>();
    var activeBooking = ViewBag.ActiveBooking as Booking;
    var workoutLogs = ViewBag.WorkoutLogs as List<Dictionary<string, string>> ?? new List<Dictionary<string, string>>();
    var loggedBookingIds = ViewBag.LoggedBookingIds as HashSet<int> ?? new HashSet<int>();
    var managedClients = ViewBag.ManagedClients as List<Booking> ?? new List<Booking>();

    int todayTotal = ViewBag.TodayTotal ?? 0;
    int todayCompleted = ViewBag.TodayCompleted ?? 0;
    int upcomingCount = ViewBag.UpcomingCount ?? 0;
    int pendingLogsCount = ViewBag.PendingLogsCount ?? 0;
    int clientCount = ViewBag.ClientCount ?? 0;
    var nextSlot = ViewBag.NextSlot as Booking;

    Dictionary<string, string>? existingActiveLog = activeBooking != null
        ? workoutLogs.FirstOrDefault(l => l.GetValueOrDefault("BookingId") == activeBooking.BookingId.ToString())
        : null;
}

<style>
    .tr-top-strip {
        display: flex;
        align-items: flex-end;
        justify-content: space-between;
        gap: 16px;
        flex-wrap: wrap;
        margin-bottom: 22px;
    }
    .tr-kpi-grid {
```

#### 1.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Trainer/Index` ที่นี่)*


### 2. หน้า `SaveWorkoutLog`
#### 2.1 Controller Action (`TrainerController.SaveWorkoutLog(int bookingId,
        string? email,
        string? exercisesJson,
        string? primaryMovement,
        string? setsSummary,
        string? topLoad,
        string? rpe,
        string? feedbackNote,
        bool completeNow = false)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult SaveWorkoutLog(
        int bookingId,
        string? email,
        string? exercisesJson,
        string? primaryMovement,
        string? setsSummary,
        string? topLoad,
        string? rpe,
        string? feedbackNote,
        bool completeNow = false)
    {
        var trainer = GetCurrentTrainer(email);
        if (trainer == null) return RedirectToAction("Index", "Login");

        var booking = _db.Bookings
            .Include(b => b.User)
            .Include(b => b.Pod)
            .Include(b => b.CheckIns)
            .FirstOrDefault(b => b.BookingId == bookingId && b.TrainerId == trainer.TrainerId);

        if (booking == null)
        {
            TempData["Error"] = "ไม่พบเซสชันที่ต้องการบันทึกผลการฝึก";
            return RedirectToAction("Index", new { email = trainer.User?.Email ?? email });
        }
```


### 3. หน้า `CompleteSession`
#### 3.1 Controller Action (`TrainerController.CompleteSession(int bookingId, string? email)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult CompleteSession(int bookingId, string? email)
    {
        var trainer = GetCurrentTrainer(email);
        if (trainer == null) return RedirectToAction("Index", "Login");

        var booking = _db.Bookings
            .Include(b => b.User)
            .Include(b => b.CheckIns)
            .FirstOrDefault(b => b.BookingId == bookingId && b.TrainerId == trainer.TrainerId);

        if (booking == null)
        {
            TempData["Error"] = "ไม่พบคิวสอนที่ต้องการบันทึกจบคลาส";
            return RedirectToAction("Index", new { email = trainer.User?.Email ?? email });
        }

        MarkBookingCompleted(booking);

        TempData["Success"] = $"บันทึกจบการสอนคุณ {booking.User?.FullName} (#PG-{booking.BookingId:D5}) เรียบร้อยแล้ว";
        return RedirectToAction("Index", new { email = trainer.User?.Email ?? email });
    }

    // ================================================================
    // 2. ตารางของฉัน (MY WEEKLY SCHEDULE)
    // ================================================================
```


### 4. หน้า `Schedule`
#### 4.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.Booking>`

#### 4.2 Controller Action (`TrainerController.Schedule`)
```csharp
public IActionResult Schedule(string? email, string? weekStart = null)
    {
        EnsureTrainersSeeded();
        var trainer = GetCurrentTrainer(email);
        if (trainer == null) return RedirectToAction("Index", "Login");

        SyncExpiredCheckInsForTrainer(trainer.TrainerId);
        SetTrainerViewBag(trainer);

        DateOnly baseDate = DateOnly.FromDateTime(DateTime.Today);
        if (!string.IsNullOrWhiteSpace(weekStart) && DateOnly.TryParse(weekStart, out var parsedDate))
        {
            baseDate = parsedDate;
        }

        int diffToMonday = ((int)baseDate.DayOfWeek - (int)DayOfWeek.Monday + 7) % 7;
        var monday = baseDate.AddDays(-diffToMonday);
        var sunday = monday.AddDays(6);

        var weekBookings = _db.Bookings
            .Include(b => b.User)
            .Include(b => b.Pod)
                .ThenInclude(p => p!.Branch)
            .Include(b => b.CheckIns)
            .Where(b => b.TrainerId == trainer.TrainerId &&
```

#### 4.3 ตัวอย่างโค้ด View (`Views/Trainer/Schedule.cshtml`)
```html
@model List<PrivateGym.Models.Booking>
@using PrivateGym.Models
@using PrivateGym.Controllers
@{
    Layout = "~/Views/Shared/Trainer/_TrainerLayout.cshtml";
    ViewData["Title"] = "ตารางของฉัน (My Schedule)";

    string trainerEmail = ViewBag.Email ?? "alex@privategym.club";
    var monday = (DateOnly)(ViewBag.Monday ?? DateOnly.FromDateTime(DateTime.Today));
    var sunday = (DateOnly)(ViewBag.Sunday ?? monday.AddDays(6));
    string prevWeek = ViewBag.PrevWeek ?? monday.AddDays(-7).ToString("yyyy-MM-dd");
    string nextWeek = ViewBag.NextWeek ?? monday.AddDays(7).ToString("yyyy-MM-dd");

    var branchPods = ViewBag.BranchPods as List<Pod> ?? new List<Pod>();
    var availability = ViewBag.Availability as TrainerController.TrainerAvailabilityConfig;
    double weeklyOpenHours = ViewBag.WeeklyOpenHours != null ? Convert.ToDouble(ViewBag.WeeklyOpenHours) : 45;
    double taughtHours = ViewBag.TaughtHours != null ? Convert.ToDouble(ViewBag.TaughtHours) : 0;
    int capacityPct = ViewBag.CapacityPct ?? 0;

    int doneCount = Model.Count(b => b.Status == "Completed");
    int pendingCount = Model.Count(b => b.Status == "Confirmed");
    var today = DateOnly.FromDateTime(DateTime.Today);
    var nowTime = TimeOnly.FromDateTime(DateTime.Now);

    string[] dayLabels = new[] { "จ.", "อ.", "พ.", "พฤ.", "ศ.", "ส.", "อา." };

    var timeRows = new[]
    {
        new { Label = "07:30", Tag = "SLOT 01", MinStart = new TimeOnly(6, 0), MaxStart = new TimeOnly(8, 59) },
        new { Label = "09:00", Tag = "SLOT 02", MinStart = new TimeOnly(9, 0), MaxStart = new TimeOnly(10, 29) },
        new { Label = "10:30", Tag = "SLOT 03", MinStart = new TimeOnly(10, 30), MaxStart = new TimeOnly(11, 59) },
        new { Label = "12:00", Tag = "MIDDAY",  MinStart = new TimeOnly(12, 0), MaxStart = new TimeOnly(13, 59) },
        new { Label = "14:00", Tag = "SLOT 04", MinStart = new TimeOnly(14, 0), MaxStart = new TimeOnly(15, 29) },
        new { Label = "15:30", Tag = "SLOT 05", MinStart = new TimeOnly(15, 30), MaxStart = new TimeOnly(17, 59) },
        new { Label = "18:00", Tag = "PRIME A", MinStart = new TimeOnly(18, 0), MaxStart = new TimeOnly(19, 29) },
```

#### 4.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Trainer/Schedule` ที่นี่)*


### 5. หน้า `Availability`
#### 5.1 ViewModel / Model ที่ใช้
- `@model PrivateGym.Controllers.TrainerController.TrainerAvailabilityConfig`

#### 5.2 Controller Action (`TrainerController.Availability`)
```csharp
public IActionResult Availability(string? email)
    {
        EnsureTrainersSeeded();
        var trainer = GetCurrentTrainer(email);
        if (trainer == null) return RedirectToAction("Index", "Login");

        SetTrainerViewBag(trainer);
        var model = ReadAvailability(trainer.TrainerId);
        return View(model);
    }

    [HttpPost]
    [ValidateAntiForgeryToken]
    public IActionResult SaveWeeklyAvailability(string? email, int[]? activeDays, string[]? selectedSlots)
    {
        var trainer = GetCurrentTrainer(email);
        if (trainer == null) return RedirectToAction("Index", "Login");

        var config = ReadAvailability(trainer.TrainerId);
        var activeSet = (activeDays ?? Array.Empty<int>()).ToHashSet();
        var slotsByDay = new Dictionary<int, List<string>>();

        if (selectedSlots != null)
        {
            foreach (var item in selectedSlots)
```

#### 5.3 ตัวอย่างโค้ด View (`Views/Trainer/Availability.cshtml`)
```html
@model PrivateGym.Controllers.TrainerController.TrainerAvailabilityConfig
@using PrivateGym.Controllers
@{
    Layout = "~/Views/Shared/Trainer/_TrainerLayout.cshtml";
    ViewData["Title"] = "จัดการเวลาว่าง & สล็อตการสอน (Availability)";
    string trainerEmail = ViewBag.Email ?? "alex@privategym.club";
    double totalWeeklyHours = Math.Round(Model.WeeklyDays.Where(d => d.IsActive).Sum(d => d.HoursPerDay), 1);
    int totalWeeklySlots = Model.WeeklyDays.Where(d => d.IsActive).Sum(d => d.EnabledSlots.Count);
    int activeDaysCount = Model.WeeklyDays.Count(d => d.IsActive);
}

<style>
    .av-panel {
        background: #09090b;
        border: 1px solid #27272a;
        border-radius: 12px;
        overflow: hidden;
        margin-bottom: 20px;
    }
    .av-panel-head {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 12px;
        padding: 15px 20px;
        border-bottom: 1px solid #27272a;
        background: #0c0c0f;
    }

    /* Pill Toggle Switch */
    .av-switch {
        position: relative;
        display: inline-block;
        width: 40px;
        height: 22px;
```

#### 5.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Trainer/Availability` ที่นี่)*


### 6. หน้า `SaveWeeklyAvailability`
#### 6.1 Controller Action (`TrainerController.SaveWeeklyAvailability(string? email, int[]? activeDays, string[]? selectedSlots)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult SaveWeeklyAvailability(string? email, int[]? activeDays, string[]? selectedSlots)
    {
        var trainer = GetCurrentTrainer(email);
        if (trainer == null) return RedirectToAction("Index", "Login");

        var config = ReadAvailability(trainer.TrainerId);
        var activeSet = (activeDays ?? Array.Empty<int>()).ToHashSet();
        var slotsByDay = new Dictionary<int, List<string>>();

        if (selectedSlots != null)
        {
            foreach (var item in selectedSlots)
            {
                var parts = item.Split('|', 2);
                if (parts.Length == 2 && int.TryParse(parts[0], out int dIdx) && ClubSlotStarts.Contains(parts[1]))
                {
                    if (!slotsByDay.ContainsKey(dIdx)) slotsByDay[dIdx] = new List<string>();
                    if (!slotsByDay[dIdx].Contains(parts[1])) slotsByDay[dIdx].Add(parts[1]);
                }
            }
        }

        for (int i = 0; i < config.WeeklyDays.Count; i++)
        {
            var day = config.WeeklyDays[i];
```


### 7. หน้า `AddDateOverride`
#### 7.1 Controller Action (`TrainerController.AddDateOverride(string? email, string blockDate, string blockType, string? timeWindow, string reason)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult AddDateOverride(string? email, string blockDate, string blockType, string? timeWindow, string reason)
    {
        var trainer = GetCurrentTrainer(email);
        if (trainer == null) return RedirectToAction("Index", "Login");

        if (string.IsNullOrWhiteSpace(blockDate))
        {
            TempData["Error"] = "กรุณาเลือกวันที่ต้องการบล็อกเวลา";
            return RedirectToAction("Availability", new { email = trainer.User?.Email ?? email });
        }

        var config = ReadAvailability(trainer.TrainerId);
        config.Overrides.Insert(0, new AvailabilityOverride
        {
            Id = Guid.NewGuid().ToString("N")[..8],
            Date = blockDate.Trim(),
            BlockType = string.IsNullOrWhiteSpace(blockType) ? "ทั้งวัน (Full Day)" : blockType.Trim(),
            TimeWindow = string.IsNullOrWhiteSpace(timeWindow) ? "ทุกสล็อต (08:00 - 20:45 น.)" : timeWindow.Trim(),
            Reason = string.IsNullOrWhiteSpace(reason) ? "ติดภารกิจส่วนตัว" : reason.Trim()
        });

        WriteAvailability(trainer.TrainerId, config);
        TempData["Success"] = $"บันทึกวันหยุด/บล็อกช่วงเวลาวันที่ {blockDate} เรียบร้อยแล้ว";
        return RedirectToAction("Availability", new { email = trainer.User?.Email ?? email });
    }
```


### 8. หน้า `DeleteDateOverride`
#### 8.1 Controller Action (`TrainerController.DeleteDateOverride(string? email, string overrideId)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult DeleteDateOverride(string? email, string overrideId)
    {
        var trainer = GetCurrentTrainer(email);
        if (trainer == null) return RedirectToAction("Index", "Login");

        var config = ReadAvailability(trainer.TrainerId);
        config.Overrides.RemoveAll(o => o.Id == overrideId);
        WriteAvailability(trainer.TrainerId, config);

        TempData["Success"] = "ลบรายการบล็อกเวลาเรียบร้อยแล้ว";
        return RedirectToAction("Availability", new { email = trainer.User?.Email ?? email });
    }

    // ================================================================
    // 4. ลูกค้าในการดูแล (MY CLIENTS & QUOTA TRACKING)
    // ================================================================
    public IActionResult Clients(string? email, string? search = "", string? statusFilter = "all")
    {
        EnsureTrainersSeeded();
        var trainer = GetCurrentTrainer(email);
        if (trainer == null) return RedirectToAction("Index", "Login");

        SetTrainerViewBag(trainer);

        var trainerBookings = _db.Bookings
```


### 9. หน้า `Clients`
#### 9.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.User>`

#### 9.2 Controller Action (`TrainerController.Clients`)
```csharp
public IActionResult Clients(string? email, string? search = "", string? statusFilter = "all")
    {
        EnsureTrainersSeeded();
        var trainer = GetCurrentTrainer(email);
        if (trainer == null) return RedirectToAction("Index", "Login");

        SetTrainerViewBag(trainer);

        var trainerBookings = _db.Bookings
            .Include(b => b.User)
                .ThenInclude(u => u!.HomeBranch)
            .Include(b => b.User)
                .ThenInclude(u => u!.MemberSubscriptions)
                    .ThenInclude(ms => ms.Package)
            .Include(b => b.Pod)
            .Include(b => b.CheckIns)
            .Where(b => b.TrainerId == trainer.TrainerId)
            .OrderByDescending(b => b.BookingDate)
            .ThenByDescending(b => b.StartTime)
            .ToList();

        var clients = trainerBookings
            .GroupBy(b => b.UserId)
            .Select(g => g.First().User)
            .Where(u => u != null)
```

#### 9.3 ตัวอย่างโค้ด View (`Views/Trainer/Clients.cshtml`)
```html
@model List<PrivateGym.Models.User>
@using PrivateGym.Models
@{
    Layout = "~/Views/Shared/Trainer/_TrainerLayout.cshtml";
    ViewData["Title"] = "รายชื่อลูกค้าในการดูแล (Clients)";

    string trainerEmail = ViewBag.Email ?? "alex@privategym.club";
    string search = ViewBag.Search ?? "";
    string statusFilter = ViewBag.StatusFilter ?? "all";
    var trainerBookings = ViewBag.TrainerBookings as List<Booking> ?? new List<Booking>();
    var workoutLogs = ViewBag.WorkoutLogs as List<Dictionary<string, string>> ?? new List<Dictionary<string, string>>();

    int totalClients = ViewBag.TotalClients ?? 0;
    int avgCompliance = ViewBag.AvgCompliance ?? 100;
    int quotaAtRisk = ViewBag.QuotaAtRisk ?? 0;

    var today = DateOnly.FromDateTime(DateTime.Today);
    var nowTime = TimeOnly.FromDateTime(DateTime.Now);
}

<style>
    .cl-header {
        display: flex;
        align-items: flex-end;
        justify-content: space-between;
        gap: 16px;
        flex-wrap: wrap;
        margin-bottom: 22px;
    }
    .cl-kpi-strip {
        display: grid;
        grid-template-columns: repeat(3, minmax(140px, 1fr));
        gap: 12px;
    }
    .cl-kpi-box {
```

#### 9.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Trainer/Clients` ที่นี่)*


### 10. หน้า `History`
#### 10.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.Booking>`

#### 10.2 Controller Action (`TrainerController.History`)
```csharp
public IActionResult History(string? email, string? filter = "all", string? search = "")
    {
        EnsureTrainersSeeded();
        var trainer = GetCurrentTrainer(email);
        if (trainer == null) return RedirectToAction("Index", "Login");

        SyncExpiredCheckInsForTrainer(trainer.TrainerId);
        SetTrainerViewBag(trainer);

        var today = DateOnly.FromDateTime(DateTime.Today);
        var nowTime = TimeOnly.FromDateTime(DateTime.Now);

        var pastBookings = _db.Bookings
            .Include(b => b.User)
            .Include(b => b.Pod)
                .ThenInclude(p => p!.Branch)
            .Include(b => b.CheckIns)
            .Where(b => b.TrainerId == trainer.TrainerId)
            .OrderByDescending(b => b.BookingDate)
            .ThenByDescending(b => b.StartTime)
            .ToList()
            .Where(b =>
                b.Status == "Completed" ||
                b.Status == "Cancelled" ||
                b.BookingDate < today ||
```

#### 10.3 ตัวอย่างโค้ด View (`Views/Trainer/History.cshtml`)
```html
@model List<PrivateGym.Models.Booking>
@using PrivateGym.Models
@{
    Layout = "~/Views/Shared/Trainer/_TrainerLayout.cshtml";
    ViewData["Title"] = "ประวัติการทำงานและเซสชันที่ผ่านมา";

    string trainerEmail = ViewBag.Email ?? "alex@privategym.club";
    string currentFilter = ViewBag.Filter ?? "all";
    string search = ViewBag.Search ?? "";

    int allCount = ViewBag.AllCount ?? 0;
    int completedCount = ViewBag.CompletedCount ?? 0;
    int noShowCount = ViewBag.NoShowCount ?? 0;
    int cancelledCount = ViewBag.CancelledCount ?? 0;

    decimal ratePerSession = ViewBag.RatePerSession != null ? Convert.ToDecimal(ViewBag.RatePerSession) : 800m;
    decimal estPayout = ViewBag.EstPayout != null ? Convert.ToDecimal(ViewBag.EstPayout) : 0m;
    int attendanceRate = ViewBag.AttendanceRate ?? 100;
    var workoutLogs = ViewBag.WorkoutLogs as List<Dictionary<string, string>> ?? new List<Dictionary<string, string>>();

    int tierTarget = 60;
    int tierPct = Math.Min(100, (int)Math.Round(completedCount * 100.0 / tierTarget));
}

<style>
    .hi-kpi-grid {
        display: grid;
        grid-template-columns: repeat(4, minmax(0, 1fr));
        gap: 14px;
        margin-bottom: 22px;
    }
    .hi-kpi-card {
        background: #09090b;
        border: 1px solid #27272a;
        border-radius: 12px;
```

#### 10.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Trainer/History` ที่นี่)*


### 11. หน้า `ExportHistoryCsv`
#### 11.1 Controller Action (`TrainerController.ExportHistoryCsv(string? email)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult ExportHistoryCsv(string? email)
    {
        var trainer = GetCurrentTrainer(email);
        if (trainer == null) return RedirectToAction("Index", "Login");

        var bookings = _db.Bookings
            .Include(b => b.User)
            .Include(b => b.Pod)
            .Where(b => b.TrainerId == trainer.TrainerId)
            .OrderByDescending(b => b.BookingDate)
            .ThenByDescending(b => b.StartTime)
            .ToList();

        decimal rate = trainer.HourlyRate ?? 800m;
        var sb = new StringBuilder();
        sb.AppendLine("BookingCode,Date,StartTime,EndTime,MemberName,PodName,Status,PayoutTHB");
        foreach (var b in bookings)
        {
            decimal payout = b.Status == "Completed" ? rate : 0m;
            string member = (b.User?.FullName ?? "-").Replace(",", " ");
            string pod = (b.Pod?.PodName ?? "-").Replace(",", " ");
            sb.AppendLine($"#PG-{b.BookingId:D5},{b.BookingDate:yyyy-MM-dd},{b.StartTime:HH:mm},{b.EndTime:HH:mm},{member},{pod},{b.Status},{payout:F0}");
        }

        byte[] bytes = Encoding.UTF8.GetPreamble().Concat(Encoding.UTF8.GetBytes(sb.ToString())).ToArray();
```


### 12. หน้า `Profile`
#### 12.1 ViewModel / Model ที่ใช้
- `@model PrivateGym.Models.Trainer`

#### 12.2 Controller Action (`TrainerController.Profile`)
```csharp
public IActionResult Profile(string? email)
    {
        EnsureTrainersSeeded();
        var trainer = GetCurrentTrainer(email);
        if (trainer == null) return RedirectToAction("Index", "Login");

        SetTrainerViewBag(trainer);

        var trainerBookings = _db.Bookings
            .Where(b => b.TrainerId == trainer.TrainerId)
            .ToList();

        int completedSessions = trainerBookings.Count(b => b.Status == "Completed");
        int totalClients = trainerBookings.Select(b => b.UserId).Distinct().Count();
        int nonCancelled = trainerBookings.Count(b => b.Status != "Cancelled");
        int attendanceRate = nonCancelled > 0 ? (int)Math.Round(completedSessions * 100.0 / nonCancelled) : 100;

        string key = ((trainer.User?.Email ?? "") + " " + (trainer.User?.FullName ?? "")).ToLower();
        string avatarPath = key.Contains("ken") ? "/images/trainer-ken.jpg"
            : key.Contains("mew") ? "/images/trainer-mew.jpg"
            : key.Contains("sarah") ? "/images/trainer-sarah.jpg"
            : "/images/trainer-alex.jpg";

        ViewBag.CompletedSessions = completedSessions;
        ViewBag.TotalClients = totalClients;
```

#### 12.3 ตัวอย่างโค้ด View (`Views/Trainer/Profile.cshtml`)
```html
@model PrivateGym.Models.Trainer
@{
    ViewData["Title"] = "โปรไฟล์และความเชี่ยวชาญโค้ช";
    Layout = "~/Views/Shared/Trainer/_TrainerLayout.cshtml";

    string trainerEmail = Model.User?.Email ?? ViewBag.Email ?? "alex@privategym.club";
    string trainerName = Model.User?.FullName ?? "Coach PrivateGym";
    string branchName = Model.User?.HomeBranch?.BranchName ?? "สาขาทองหล่อ";
    decimal rate = Model.HourlyRate ?? 1500m;

    int completedSessions = ViewBag.CompletedSessions ?? 0;
    int totalClients = ViewBag.TotalClients ?? 0;
    int attendanceRate = ViewBag.AttendanceRate ?? 100;
    string avatarPath = ViewBag.AvatarPath ?? "/images/trainer-alex.jpg";
    var credentials = ViewBag.Credentials as List<string> ?? new List<string>();
}

<style>
    .pf-grid {
        display: grid;
        grid-template-columns: minmax(290px, 370px) minmax(0, 1fr);
        gap: 20px;
        align-items: start;
    }
    .pf-panel {
        background: #09090b;
        border: 1px solid #27272a;
        border-radius: 12px;
        overflow: hidden;
    }
    .pf-panel-head {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 10px;
```

#### 12.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Trainer/Profile` ที่นี่)*


### 13. หน้า `UpdateProfile`
#### 13.1 Controller Action (`TrainerController.UpdateProfile(int trainerId, string? email, string? fullName, string? phone, string? specialty, string? bio, string? credentialsJson)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult UpdateProfile(int trainerId, string? email, string? fullName, string? phone, string? specialty, string? bio, string? credentialsJson)
    {
        var trainer = _db.Trainers
            .Include(t => t.User)
            .FirstOrDefault(t => t.TrainerId == trainerId);

        if (trainer != null)
        {
            if (trainer.User != null)
            {
                if (!string.IsNullOrWhiteSpace(fullName))
                {
                    trainer.User.FullName = fullName.Trim();
                }
                if (!string.IsNullOrWhiteSpace(phone))
                {
                    trainer.User.Phone = phone.Trim();
                }
            }
            trainer.Specialty = specialty?.Trim();
            trainer.Bio = bio?.Trim();
            _db.SaveChanges();

            if (!string.IsNullOrWhiteSpace(credentialsJson))
            {
```



### Accountant Portal (`AccountantController`)

### 1. หน้า `Index`
#### 1.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.Payment>`

#### 1.2 Controller Action (`AccountantController.Index`)
```csharp
public IActionResult Index(string? email)
    {
        EnsureAccountantSeeded();
        var user = GetCurrentAccountant(email);
        SetAccountantViewBag(user);

        var allPayments = _db.Payments
            .Include(p => p.User)
                .ThenInclude(u => u.HomeBranch)
            .Include(p => p.Package)
            .OrderByDescending(p => p.PaymentDate)
            .ThenByDescending(p => p.PaymentId)
            .ToList();

        var successPayments = allPayments.Where(p => p.Status == "Success").ToList();
        var pendingPayments = allPayments.Where(p => p.Status == "Pending").ToList();
        var failedPayments = allPayments.Where(p => p.Status == "Failed").ToList();

        var now = DateTime.Now;
        decimal totalRevenue = successPayments.Sum(p => p.Amount);
        decimal thisMonthRevenue = successPayments
            .Where(p => p.PaymentDate.HasValue && p.PaymentDate.Value.Month == now.Month && p.PaymentDate.Value.Year == now.Year)
            .Sum(p => p.Amount);

        decimal pendingAmount = pendingPayments.Sum(p => p.Amount);
```

#### 1.3 ตัวอย่างโค้ด View (`Views/Accountant/Index.cshtml`)
```html
@model List<PrivateGym.Models.Payment>

@{
    ViewData["Title"] = "ภาพรวมรายรับและการเงิน";
    Layout = "~/Views/Shared/Accountant/_AccountantLayout.cshtml";

    decimal totalRevenue = ViewBag.TotalRevenue is decimal tr ? tr : 0m;
    decimal thisMonthRevenue = ViewBag.ThisMonthRevenue is decimal tm ? tm : 0m;
    decimal pendingAmount = ViewBag.PendingAmount is decimal pa ? pa : 0m;
    int pendingCount = ViewBag.PendingCount is int pc ? pc : 0;
    int successCount = ViewBag.SuccessCount is int sc ? sc : 0;
    int activeSubCount = ViewBag.ActiveSubCount is int asc ? asc : 0;

    decimal promptPayTotal = ViewBag.PromptPayTotal is decimal pp ? pp : 0m;
    decimal creditCardTotal = ViewBag.CreditCardTotal is decimal cc ? cc : 0m;
    decimal bankTransferTotal = ViewBag.BankTransferTotal is decimal bt ? bt : 0m;

    decimal safeTotal = totalRevenue > 0 ? totalRevenue : 1m;
    int ppPct = (int)Math.Round(promptPayTotal * 100m / safeTotal);
    int ccPct = (int)Math.Round(creditCardTotal * 100m / safeTotal);
    int btPct = (int)Math.Round(bankTransferTotal * 100m / safeTotal);

    var recentPayments = Model ?? new List<PrivateGym.Models.Payment>();

    string FormatMethod(string? m) => m switch
    {
        "CreditCard" => "บัตรเครดิต/เดบิต",
        "BankTransfer" => "โอนผ่านธนาคาร",
        _ => "QR PromptPay"
    };
}

<style>
    .acc-kpi-grid {
        display: grid;
```

#### 1.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Accountant/Index` ที่นี่)*


### 2. หน้า `Payments`
#### 2.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.Payment>`

#### 2.2 Controller Action (`AccountantController.Payments`)
```csharp
public IActionResult Payments(string? email, string? status = "all", string? method = "all", string? search = "")
    {
        EnsureAccountantSeeded();
        var user = GetCurrentAccountant(email);
        SetAccountantViewBag(user);

        var query = _db.Payments
            .Include(p => p.User)
                .ThenInclude(u => u.HomeBranch)
            .Include(p => p.Package)
            .AsQueryable();

        if (!string.IsNullOrWhiteSpace(status) && status != "all")
        {
            query = query.Where(p => p.Status == status);
        }

        if (!string.IsNullOrWhiteSpace(method) && method != "all")
        {
            query = query.Where(p => p.PaymentMethod == method);
        }

        var list = query
            .OrderByDescending(p => p.PaymentDate)
            .ThenByDescending(p => p.PaymentId)
```

#### 2.3 ตัวอย่างโค้ด View (`Views/Accountant/Payments.cshtml`)
```html
@model List<PrivateGym.Models.Payment>

@{
    ViewData["Title"] = "ตรวจรับชำระเงิน";
    Layout = "~/Views/Shared/Accountant/_AccountantLayout.cshtml";

    var list = Model ?? new List<PrivateGym.Models.Payment>();
    string filterStatus = ViewBag.FilterStatus as string ?? "all";
    string filterMethod = ViewBag.FilterMethod as string ?? "all";
    string search = ViewBag.Search as string ?? "";

    int allCount = ViewBag.AllCount is int ac ? ac : 0;
    int pendingCount = ViewBag.PendingCount is int pc ? pc : 0;
    int successCount = ViewBag.SuccessCount is int sc ? sc : 0;
    int failedCount = ViewBag.FailedCount is int fc ? fc : 0;

    string FormatMethod(string? m) => m switch
    {
        "CreditCard" => "บัตรเครดิต/เดบิต",
        "BankTransfer" => "โอนผ่านธนาคาร",
        _ => "QR PromptPay"
    };
}

<main class="cd-content">
    <div class="cd-page-header" style="margin-bottom: 16px;">
        <div>
            <h1 class="cd-page-title">ตรวจสอบและอนุมัติรายการชำระเงิน</h1>
            <p class="cd-page-subtext">
                ตรวจสอบหลักฐานการชำระเงินจากสมาชิก, อนุมัติบิลค้างชำระรอบถัดไป และจัดการสถานะรายการโอน
            </p>
        </div>
    </div>

    @if (TempData["Success"] != null)
```

#### 2.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Accountant/Payments` ที่นี่)*


### 3. หน้า `ApprovePayment`
#### 3.1 Controller Action (`AccountantController.ApprovePayment(int paymentId, string? email)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
[HttpPost]
    public IActionResult ApprovePayment(int paymentId, string? email)
    {
        var payment = _db.Payments
            .Include(p => p.User)
            .Include(p => p.Package)
            .FirstOrDefault(p => p.PaymentId == paymentId);

        if (payment == null)
        {
            TempData["Error"] = "ไม่พบรายการชำระเงินที่ต้องการอนุมัติ";
            return RedirectToAction("Payments", new { email });
        }

        if (payment.Status == "Success")
        {
            TempData["Error"] = "รายการนี้ได้รับการอนุมัติเรียบร้อยแล้ว";
            return RedirectToAction("Payments", new { email });
        }

        payment.Status = "Success";
        payment.PaymentDate = DateTime.Now;
        if (string.IsNullOrWhiteSpace(payment.SlipReference))
        {
            payment.SlipReference = $"INV-{DateTime.Now:yyyyMMdd}-ACC{payment.PaymentId:D4}";
```


### 4. หน้า `RejectPayment`
#### 4.1 Controller Action (`AccountantController.RejectPayment(int paymentId, string? email)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
[HttpPost]
    public IActionResult RejectPayment(int paymentId, string? email)
    {
        var payment = _db.Payments
            .Include(p => p.User)
            .FirstOrDefault(p => p.PaymentId == paymentId);

        if (payment == null)
        {
            TempData["Error"] = "ไม่พบรายการชำระเงินที่ต้องการปฏิเสธ";
            return RedirectToAction("Payments", new { email });
        }

        var today = DateOnly.FromDateTime(DateTime.Today);
        var scheduledSub = _db.MemberSubscriptions
            .Where(s => s.UserId == payment.UserId &&
                        s.PackageId == payment.PackageId &&
                        s.Status == "Active" &&
                        s.StartDate > today)
            .OrderByDescending(s => s.SubscriptionId)
            .FirstOrDefault();

        if (scheduledSub != null)
        {
            _db.MemberSubscriptions.Remove(scheduledSub);
```


### 5. หน้า `TaxInvoices`
#### 5.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.Payment>`

#### 5.2 Controller Action (`AccountantController.TaxInvoices`)
```csharp
public IActionResult TaxInvoices(string? email, string? search = "", string? taxOnly = "all")
    {
        EnsureAccountantSeeded();
        var user = GetCurrentAccountant(email);
        SetAccountantViewBag(user);

        var paidList = _db.Payments
            .Include(p => p.User)
                .ThenInclude(u => u.HomeBranch)
            .Include(p => p.Package)
            .Where(p => p.Status == "Success")
            .OrderByDescending(p => p.PaymentDate)
            .ThenByDescending(p => p.PaymentId)
            .ToList();

        if (taxOnly == "tax")
        {
            paidList = paidList.Where(p => !string.IsNullOrWhiteSpace(p.User?.TaxId)).ToList();
        }

        if (!string.IsNullOrWhiteSpace(search))
        {
            string q = search.Trim().ToLower();
            paidList = paidList.Where(p =>
                (p.User?.FullName?.ToLower().Contains(q) ?? false) ||
```

#### 5.3 ตัวอย่างโค้ด View (`Views/Accountant/TaxInvoices.cshtml`)
```html
@model List<PrivateGym.Models.Payment>

@{
    ViewData["Title"] = "ใบเสร็จและใบกำกับภาษี";
    Layout = "~/Views/Shared/Accountant/_AccountantLayout.cshtml";

    var list = Model ?? new List<PrivateGym.Models.Payment>();
    string search = ViewBag.Search as string ?? "";
    string taxOnly = ViewBag.TaxOnly as string ?? "all";

    string FormatMethod(string? m) => m switch
    {
        "CreditCard" => "บัตรเครดิต/เดบิต",
        "BankTransfer" => "โอนผ่านธนาคาร",
        _ => "QR PromptPay"
    };
}

<style>
    .inv-modal-backdrop {
        display: none;
        position: fixed;
        inset: 0;
        background: rgba(0, 0, 0, 0.78);
        backdrop-filter: blur(4px);
        z-index: 10050;
        align-items: center;
        justify-content: center;
        padding: 16px;
    }

    .inv-modal-backdrop.show {
        display: flex;
    }

```

#### 5.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Accountant/TaxInvoices` ที่นี่)*


### 6. หน้า `Subscriptions`
#### 6.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.MemberSubscription>`

#### 6.2 Controller Action (`AccountantController.Subscriptions`)
```csharp
public IActionResult Subscriptions(string? email, string? filter = "all")
    {
        EnsureAccountantSeeded();
        var user = GetCurrentAccountant(email);
        SetAccountantViewBag(user);

        var today = DateOnly.FromDateTime(DateTime.Today);
        var allSubs = _db.MemberSubscriptions
            .Include(s => s.User)
                .ThenInclude(u => u.HomeBranch)
            .Include(s => s.Package)
            .OrderByDescending(s => s.SubscriptionId)
            .ToList();

        var activeList = allSubs.Where(s => s.Status == "Active" && s.StartDate <= today && s.EndDate >= today).ToList();
        var scheduledList = allSubs.Where(s => s.Status == "Active" && s.StartDate > today).ToList();
        var expiringList = activeList.Where(s => (s.EndDate.DayNumber - today.DayNumber) <= 7).ToList();
        var expiredList = allSubs.Where(s => s.Status != "Active" || s.EndDate < today).ToList();

        var displayList = (filter ?? "all").ToLower() switch
        {
            "active" => activeList,
            "scheduled" => scheduledList,
            "expiring" => expiringList,
            "expired" => expiredList,
```

#### 6.3 ตัวอย่างโค้ด View (`Views/Accountant/Subscriptions.cshtml`)
```html
@model List<PrivateGym.Models.MemberSubscription>

@{
    ViewData["Title"] = "รอบบิลสมาชิก";
    Layout = "~/Views/Shared/Accountant/_AccountantLayout.cshtml";

    var list = Model ?? new List<PrivateGym.Models.MemberSubscription>();
    var today = DateOnly.FromDateTime(DateTime.Today);
    string filter = (ViewBag.Filter as string ?? "all").ToLower();

    int allCount = ViewBag.AllCount is int ac ? ac : 0;
    int activeCount = ViewBag.ActiveCount is int actc ? actc : 0;
    int scheduledCount = ViewBag.ScheduledCount is int sc ? sc : 0;
    int expiringCount = ViewBag.ExpiringCount is int exc ? exc : 0;
    int expiredCount = ViewBag.ExpiredCount is int expc ? expc : 0;
}

<main class="cd-content">
    <div class="cd-page-header" style="margin-bottom: 16px;">
        <div>
            <h1 class="cd-page-title">ติดตามสัญญาสมาชิกและรอบบิล</h1>
            <p class="cd-page-subtext">
                ตรวจสอบวันเริ่มต้น-สิ้นสุดรอบบิลของสมาชิก, รายการรอต่ออายุรอบถัดไป และโควต้าคงเหลือในแต่ละสัญญา
            </p>
        </div>
    </div>

    <div class="acc-filter-bar">
        <div class="acc-chips">
            <a asp-controller="Accountant" asp-action="Subscriptions" asp-route-email="@ViewBag.Email" asp-route-filter="all"
               class="acc-chip @(filter == "all" ? "active" : "")">ทั้งหมด (@allCount)</a>
            <a asp-controller="Accountant" asp-action="Subscriptions" asp-route-email="@ViewBag.Email" asp-route-filter="active"
               class="acc-chip @(filter == "active" ? "active" : "")">ใช้งานอยู่ (@activeCount)</a>
            <a asp-controller="Accountant" asp-action="Subscriptions" asp-route-email="@ViewBag.Email" asp-route-filter="scheduled"
               class="acc-chip @(filter == "scheduled" ? "active" : "")">รอรอบบิลถัดไป (@scheduledCount)</a>
```

#### 6.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Accountant/Subscriptions` ที่นี่)*



### Admin Portal (`AdminController`)

### 1. หน้า `Index`
#### 1.1 ViewModel / Model ที่ใช้
- `@model PrivateGym.ViewModels.AdminDashboardViewModel`

#### 1.2 Controller Action (`AdminController.Index`)
```csharp
public IActionResult Index(string? search, string? status, string? pkg)
    {
        Csi402dbContext.EnsureAllBranchesPodsAndTrainersSeeded(_db);
        ViewData["Username"] = "Admin";
        var model = BuildAdminDashboardData(search, status, pkg, activeTab: "all");
        ViewBag.Search = search ?? "";
        ViewBag.Status = status ?? "all";
        ViewBag.Pkg = pkg ?? "all";
        ViewBag.AllPackages = _db.Packages.OrderBy(p => p.Price).ToList();
        return View(model);
    }

    // หน้าจัดการสมาชิก (Members): กรองแท็บ, ค้นหา, และแบ่งหน้า Pagination จริง
    public IActionResult UserList(string? search, string? status, string? pkg, string? tab = "all", int page = 1, int pageSize = 10)
    {
        Csi402dbContext.EnsureAllBranchesPodsAndTrainersSeeded(_db);
        ViewData["Username"] = "Admin";
        if (pageSize != 10 && pageSize != 25 && pageSize != 50) pageSize = 10;

        var model = BuildAdminDashboardData(search, status, pkg, activeTab: tab ?? "all");
        int filteredCount = model.Members.Count;
        int totalPages = Math.Max(1, (int)Math.Ceiling(filteredCount / (double)pageSize));
        page = Math.Clamp(page, 1, totalPages);

        model.Members = model.Members
```

#### 1.3 ตัวอย่างโค้ด View (`Views/Admin/Index.cshtml`)
```html
@model PrivateGym.ViewModels.AdminDashboardViewModel
@{
    ViewData["Title"] = "แดชบอร์ดบริหารและจัดการระบบ";
    Layout = "~/Views/Shared/Admin/_AdminLayout.cshtml";
}

<div class="container-fluid py-3 px-4">

    <!-- 1. Header Section -->
    <div class="adm-header-wrap">
        <div class="adm-title-block">
            <h1>
                <span style="color: var(--adm-red);">&#x25A0;</span> แดชบอร์ดบริหารและจัดการระบบ
                <span style="font-size: 13px; font-weight: 400; color: var(--adm-text-dim);">(Executive & Member Management)</span>
            </h1>
            <p class="adm-subtitle">
                ข้อมูลภาพรวมธุรกิจ สมาชิก และการปฏิบัติการประจำวันที่ @DateTime.Now.ToString("dd เม.ย. yyyy") &bull; สถานะโหนดศูนย์กรุงเทพฯ (Thonglor HQ)
            </p>
        </div>

        <div class="adm-header-actions">
            <a asp-controller="Admin" asp-action="ExportDashboardCsv" class="adm-btn-ghost">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
                ส่งออกรายงาน CSV
            </a>
            <a asp-controller="Admin" asp-action="AddUser" class="adm-btn-red">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><line x1="12" y1="5" x2="12" y2="19"></line><line x1="5" y1="12" x2="19" y2="12"></line></svg>
                + เพิ่มสมาชิกใหม่ (Add Member)
            </a>
        </div>
    </div>

    @if (TempData["SuccessMessage"] != null)
    {
        <div class="alert alert-success" style="background: rgba(16, 185, 129, 0.14); border: 1px solid rgba(16, 185, 129, 0.35); color: #fafafa; border-radius: 10px; padding: 12px 16px; margin-bottom: 16px; font-size: 13px;">
```

#### 1.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Admin/Index` ที่นี่)*


### 2. หน้า `UserList`
#### 2.1 ViewModel / Model ที่ใช้
- `@model PrivateGym.ViewModels.AdminDashboardViewModel`

#### 2.2 Controller Action (`AdminController.UserList`)
```csharp
public IActionResult UserList(string? search, string? status, string? pkg, string? tab = "all", int page = 1, int pageSize = 10)
    {
        Csi402dbContext.EnsureAllBranchesPodsAndTrainersSeeded(_db);
        ViewData["Username"] = "Admin";
        if (pageSize != 10 && pageSize != 25 && pageSize != 50) pageSize = 10;

        var model = BuildAdminDashboardData(search, status, pkg, activeTab: tab ?? "all");
        int filteredCount = model.Members.Count;
        int totalPages = Math.Max(1, (int)Math.Ceiling(filteredCount / (double)pageSize));
        page = Math.Clamp(page, 1, totalPages);

        model.Members = model.Members
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .ToList();

        ViewBag.ActiveTab = tab ?? "all";
        ViewBag.Search = search;
        ViewBag.Status = status;
        ViewBag.Pkg = pkg;
        ViewBag.Page = page;
        ViewBag.PageSize = pageSize;
        ViewBag.TotalPages = totalPages;
        ViewBag.FilteredCount = filteredCount;
        ViewBag.AllPackages = _db.Packages.OrderBy(p => p.Price).ToList();
```

#### 2.3 ตัวอย่างโค้ด View (`Views/Admin/UserList.cshtml`)
```html
@model PrivateGym.ViewModels.AdminDashboardViewModel
@{
    ViewData["Title"] = "จัดการสมาชิกทั้งหมด";
    Layout = "~/Views/Shared/Admin/_AdminLayout.cshtml";
    string activeTab = ViewBag.ActiveTab ?? "all";
    string currentSearch = ViewBag.Search ?? "";
    string currentStatus = ViewBag.Status ?? "all";
    string currentPkg = ViewBag.Pkg ?? "all";
}

<div class="container-fluid py-3 px-4">

    <!-- Flash message -->
    @if (TempData["SuccessMessage"] != null)
    {
        <div class="alert alert-success alert-dismissible fade show border-0 bg-success bg-opacity-25 text-white mb-3 d-flex align-items-center justify-content-between" role="alert">
            <div class="d-flex align-items-center gap-2">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/></svg>
                <span>@TempData["SuccessMessage"]</span>
            </div>
            <button type="button" class="btn-close btn-close-white" data-bs-dismiss="alert" aria-label="Close"></button>
        </div>
    }
    @if (TempData["ErrorMessage"] != null)
    {
        <div class="alert alert-danger alert-dismissible fade show border-0 bg-danger bg-opacity-25 text-white mb-3 d-flex align-items-center justify-content-between" role="alert">
            <div class="d-flex align-items-center gap-2">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm1 15h-2v-2h2v2zm0-4h-2V7h2v6z"/></svg>
                <span>@TempData["ErrorMessage"]</span>
            </div>
            <button type="button" class="btn-close btn-close-white" data-bs-dismiss="alert" aria-label="Close"></button>
        </div>
    }

    <!-- 1. Header Section -->
```

#### 2.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Admin/UserList` ที่นี่)*


### 3. หน้า `Members`
#### 3.1 Controller Action (`AdminController.Members(string? search, string? status, string? pkg, string? tab = "all")`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult Members(string? search, string? status, string? pkg, string? tab = "all")
    {
        return RedirectToAction("UserList", new { search, status, pkg, tab });
    }

    // คำนวณข้อมูล Dashboard และตารางสมาชิกทั้งหมดจากฐานข้อมูลจริง
    private AdminDashboardViewModel BuildAdminDashboardData(string? search, string? status, string? pkg, string activeTab)
    {
        var todayDate = DateOnly.FromDateTime(DateTime.Today);

        // ดึงเฉพาะสมาชิก (RoleId == 4) จากฐานข้อมูลจริง ไม่เอา Admin/Staff/Trainer มาปน
        var dbUsers = _db.Users
            .Include(u => u.HomeBranch)
            .Include(u => u.Role)
            .Include(u => u.MemberSubscriptions)
                .ThenInclude(ms => ms.Package)
            .Include(u => u.Payments)
            .Where(u => (u.Role != null && u.Role.RoleName == "Member"))
            .OrderByDescending(u => u.UserId)
            .ToList();

        var memberRows = new List<AdminMemberRowViewModel>();

        foreach (var u in dbUsers)
        {
```


### 4. หน้า `RenewMemberSubscription`
#### 4.1 Controller Action (`AdminController.RenewMemberSubscription(int userId,
        int packageId = 0,
        string paymentMethod = "Cash",
        string paymentMode = "instant",
        string? slipRef = "",
        string? returnAction = "UserList")`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult RenewMemberSubscription(
        int userId,
        int packageId = 0,
        string paymentMethod = "Cash",
        string paymentMode = "instant",
        string? slipRef = "",
        string? returnAction = "UserList")
    {
        var user = _db.Users
            .Include(u => u.MemberSubscriptions)
                .ThenInclude(ms => ms.Package)
            .FirstOrDefault(u => u.UserId == userId);

        if (user == null)
        {
            TempData["ErrorMessage"] = "ไม่พบข้อมูลสมาชิก";
            return RedirectToAction(returnAction ?? "UserList");
        }

        if (user.Status == "Suspended" || user.Status == "Inactive")
        {
            TempData["ErrorMessage"] = $"ไม่สามารถต่ออายุให้ {user.FullName} ได้ เนื่องจากบัญชีถูกระงับอยู่";
            return RedirectToAction(returnAction ?? "UserList");
        }

```


### 5. หน้า `AdjustMemberQuota`
#### 5.1 Controller Action (`AdminController.AdjustMemberQuota(int userId, int addPods, int addPt, int addInBody, string reason)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult AdjustMemberQuota(int userId, int addPods, int addPt, int addInBody, string reason)
    {
        if (string.IsNullOrWhiteSpace(reason))
        {
            TempData["ErrorMessage"] = "กรุณาระบุเหตุผลการปรับแก้โควต้ากรณีพิเศษทุกครั้งเพื่อใช้ตรวจสอบย้อนหลัง";
            return RedirectToAction("EditUser", new { id = userId });
        }

        var user = _db.Users
            .Include(u => u.MemberSubscriptions)
            .FirstOrDefault(u => u.UserId == userId);

        if (user == null)
        {
            return RedirectToAction("UserList");
        }

        var sub = user.MemberSubscriptions
            .OrderByDescending(s => s.Status == "Active")
            .ThenByDescending(s => s.SubscriptionId)
            .FirstOrDefault();

        if (sub == null)
        {
            TempData["ErrorMessage"] = "สมาชิกยังไม่มีแพ็กเกจในระบบ ไม่สามารถปรับแก้โควต้าได้";
```


### 6. หน้า `ExportDashboardCsv`
#### 6.1 Controller Action (`AdminController.ExportDashboardCsv()`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
[HttpGet]
    public IActionResult ExportDashboardCsv()
    {
        var users = _db.Users
            .Include(u => u.HomeBranch)
            .Include(u => u.MemberSubscriptions).ThenInclude(s => s.Package)
            .Include(u => u.Payments)
            .Where(u => (u.Role != null && u.Role.RoleName == "Member"))
            .OrderBy(u => u.UserId)
            .ToList();

        var sb = new StringBuilder();
        sb.AppendLine("MemberCode,FullName,Email,Phone,Branch,Package,RemainingPods,RemainingPT,EndDate,TotalPaidTHB,Status");
        foreach (var u in users)
        {
            var sub = u.MemberSubscriptions.OrderByDescending(s => s.SubscriptionId).FirstOrDefault();
            decimal paid = u.Payments.Where(p => p.Status == "Success").Sum(p => p.Amount);
            sb.AppendLine($"PG-{u.UserId:D5},\"{u.FullName}\",{u.Email},{u.Phone},\"{u.HomeBranch?.BranchName ?? "-"}\",\"{sub?.Package?.PackageName ?? "-"}\",{sub?.RemainingPods ?? 0},{sub?.RemainingPt ?? 0},{sub?.EndDate.ToString("yyyy-MM-dd") ?? "-"},{paid:F0},{u.Status ?? "Active"}");
        }

        byte[] bytes = Encoding.UTF8.GetPreamble().Concat(Encoding.UTF8.GetBytes(sb.ToString())).ToArray();
        return File(bytes, "text/csv", $"privategym-members-{DateTime.Today:yyyyMMdd}.csv");
    }

    // ================================================================
```


### 7. หน้า `AddUser`
#### 7.1 ViewModel / Model ที่ใช้
- `(ใช้ ViewBag / Model จาก Controller)`

#### 7.2 Controller Action (`AdminController.AddUser`)
```csharp
public IActionResult AddUser()
    {
        ViewData["Username"] = "Admin";
        ViewBag.Branches = _db.Branches.ToList();
        ViewBag.Roles = _db.Roles.ToList();
        return View();
    }

    // บันทึกผู้ใช้งานใหม่ลงฐานข้อมูล (พร้อมสร้างสิทธิ์/โปรไฟล์ตาม Role)
    [HttpPost]
    public IActionResult AddUser(string firstName, string lastName, string email,
                                 string phone, string role, string password,
                                 int? homeBranchId, string? gender, decimal? height,
                                 decimal? weight, string? experienceLevel, string? fitnessGoal)
    {
        ViewData["Username"] = "Admin";

        if (string.IsNullOrWhiteSpace(email) || string.IsNullOrWhiteSpace(password))
        {
            ViewBag.Error = "กรุณากรอกอีเมลและรหัสผ่านให้ครบถ้วน";
            ViewBag.Branches = _db.Branches.ToList();
            ViewBag.Roles = _db.Roles.ToList();
            return View();
        }

```

#### 7.3 ตัวอย่างโค้ด View (`Views/Admin/AddUser.cshtml`)
```html
@using PrivateGym.Models
@{
    ViewData["Title"] = "เพิ่มผู้ใช้งาน";
    Layout = "~/Views/Shared/Admin/_AdminLayout.cshtml";
    var branches = ViewBag.Branches as List<Branch> ?? new List<Branch>();
    var roles = ViewBag.Roles as List<Role> ?? new List<Role>();
}

<div class="adm-page">
    <div class="adm-page-head">
        <div>
            <h1 class="adm-page-title">เพิ่มผู้ใช้งานใหม่ (Add User)</h1>
            <p class="adm-page-sub">สร้างบัญชีผู้ใช้ใหม่และบันทึกลงในฐานข้อมูล MySQL</p>
        </div>
        <a asp-controller="Admin" asp-action="UserList" class="st-btn-outline">
            &larr; กลับรายการผู้ใช้
        </a>
    </div>

    @if (!string.IsNullOrEmpty(ViewBag.Error))
    {
        <div class="alert alert-danger alert-dismissible fade show border-0 bg-danger bg-opacity-25 text-white mb-4" role="alert">
            <div class="d-flex align-items-center gap-2">
                <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm1 15h-2v-2h2v2zm0-4h-2V7h2v6z"/></svg>
                <span>@ViewBag.Error</span>
            </div>
            <button type="button" class="btn-close btn-close-white" data-bs-dismiss="alert" aria-label="Close"></button>
        </div>
    }

    <div class="row justify-content-center">
        <div class="col-lg-9">
            <div class="st-table-card" style="padding: 24px;">

                <form asp-controller="Admin" asp-action="AddUser" method="post">
```

#### 7.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Admin/AddUser` ที่นี่)*


### 8. หน้า `AddUser`
#### 8.1 ViewModel / Model ที่ใช้
- `(ใช้ ViewBag / Model จาก Controller)`

#### 8.2 Controller Action (`AdminController.AddUser`)
```csharp
[HttpPost]
    public IActionResult AddUser(string firstName, string lastName, string email,
                                 string phone, string role, string password,
                                 int? homeBranchId, string? gender, decimal? height,
                                 decimal? weight, string? experienceLevel, string? fitnessGoal)
    {
        ViewData["Username"] = "Admin";

        if (string.IsNullOrWhiteSpace(email) || string.IsNullOrWhiteSpace(password))
        {
            ViewBag.Error = "กรุณากรอกอีเมลและรหัสผ่านให้ครบถ้วน";
            ViewBag.Branches = _db.Branches.ToList();
            ViewBag.Roles = _db.Roles.ToList();
            return View();
        }

        string trimmedEmail = email.Trim();
        if (_db.Users.Any(u => u.Email == trimmedEmail))
        {
            ViewBag.Error = "อีเมลนี้มีอยู่ในระบบแล้ว กรุณาใช้อีเมลอื่น";
            ViewBag.Branches = _db.Branches.ToList();
            ViewBag.Roles = _db.Roles.ToList();
            return View();
        }

```

#### 8.3 ตัวอย่างโค้ด View (`Views/Admin/AddUser.cshtml`)
```html
@using PrivateGym.Models
@{
    ViewData["Title"] = "เพิ่มผู้ใช้งาน";
    Layout = "~/Views/Shared/Admin/_AdminLayout.cshtml";
    var branches = ViewBag.Branches as List<Branch> ?? new List<Branch>();
    var roles = ViewBag.Roles as List<Role> ?? new List<Role>();
}

<div class="adm-page">
    <div class="adm-page-head">
        <div>
            <h1 class="adm-page-title">เพิ่มผู้ใช้งานใหม่ (Add User)</h1>
            <p class="adm-page-sub">สร้างบัญชีผู้ใช้ใหม่และบันทึกลงในฐานข้อมูล MySQL</p>
        </div>
        <a asp-controller="Admin" asp-action="UserList" class="st-btn-outline">
            &larr; กลับรายการผู้ใช้
        </a>
    </div>

    @if (!string.IsNullOrEmpty(ViewBag.Error))
    {
        <div class="alert alert-danger alert-dismissible fade show border-0 bg-danger bg-opacity-25 text-white mb-4" role="alert">
            <div class="d-flex align-items-center gap-2">
                <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm1 15h-2v-2h2v2zm0-4h-2V7h2v6z"/></svg>
                <span>@ViewBag.Error</span>
            </div>
            <button type="button" class="btn-close btn-close-white" data-bs-dismiss="alert" aria-label="Close"></button>
        </div>
    }

    <div class="row justify-content-center">
        <div class="col-lg-9">
            <div class="st-table-card" style="padding: 24px;">

                <form asp-controller="Admin" asp-action="AddUser" method="post">
```

#### 8.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Admin/AddUser` ที่นี่)*


### 9. หน้า `EditUser`
#### 9.1 ViewModel / Model ที่ใช้
- `@model PrivateGym.Models.User`

#### 9.2 Controller Action (`AdminController.EditUser`)
```csharp
public IActionResult EditUser(int id)
    {
        ViewData["Username"] = "Admin";
        var user = _db.Users
            .Include(u => u.Role)
            .Include(u => u.HomeBranch)
            .FirstOrDefault(u => u.UserId == id);

        if (user == null)
        {
            TempData["ErrorMessage"] = $"ไม่พบผู้ใช้งานรหัส #{id}";
            return RedirectToAction("UserList");
        }

        ViewBag.Branches = _db.Branches.ToList();
        ViewBag.Roles = _db.Roles.ToList();
        return View(user);
    }

    [HttpPost]
    public IActionResult EditUser(int userId, string fullName, string email,
                                  string phone, string? role, string? password,
                                  int? homeBranchId, string? gender, decimal? height,
                                  decimal? weight, string? experienceLevel, string? fitnessGoal,
                                  string? taxId, string? billingAddress)
```

#### 9.3 ตัวอย่างโค้ด View (`Views/Admin/EditUser.cshtml`)
```html
@using PrivateGym.Models
@model PrivateGym.Models.User
@{
    ViewData["Title"] = "แก้ไขข้อมูลสมาชิก";
    Layout = "~/Views/Shared/Admin/_AdminLayout.cshtml";
    var branches = ViewBag.Branches as List<Branch> ?? new List<Branch>();
    var roles = ViewBag.Roles as List<Role> ?? new List<Role>();
    char initialChar = !string.IsNullOrWhiteSpace(Model.FullName) ? Model.FullName.TrimStart("คุณ".ToCharArray()).Trim().FirstOrDefault() : 'U';
}

<style>
    .ep-label {
        font-size: 12px !important;
        font-weight: 500;
        color: #a1a1aa !important;
        margin-bottom: 6px;
        display: block;
    }
    .ep-input {
        min-height: 38px;
        background: #09090b !important;
        border: 1px solid #27272a !important;
        border-radius: 8px !important;
        padding: 8px 12px !important;
        color: #fafafa !important;
        font-size: 13px !important;
    }
    .ep-input:focus {
        border-color: #e50914 !important;
        box-shadow: 0 0 0 2px rgba(229, 9, 20, 0.16) !important;
        outline: none;
    }
    .ep-input-readonly {
        min-height: 38px;
        background: #111114 !important;
```

#### 9.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Admin/EditUser` ที่นี่)*


### 10. หน้า `EditUser`
#### 10.1 ViewModel / Model ที่ใช้
- `@model PrivateGym.Models.User`

#### 10.2 Controller Action (`AdminController.EditUser`)
```csharp
[HttpPost]
    public IActionResult EditUser(int userId, string fullName, string email,
                                  string phone, string? role, string? password,
                                  int? homeBranchId, string? gender, decimal? height,
                                  decimal? weight, string? experienceLevel, string? fitnessGoal,
                                  string? taxId, string? billingAddress)
    {
        ViewData["Username"] = "Admin";

        var user = _db.Users.FirstOrDefault(u => u.UserId == userId);
        if (user == null)
        {
            TempData["ErrorMessage"] = $"ไม่พบผู้ใช้งานรหัส #{userId}";
            return RedirectToAction("UserList");
        }

        if (string.IsNullOrWhiteSpace(email) || string.IsNullOrWhiteSpace(fullName))
        {
            ViewBag.Error = "กรุณากรอกชื่อ-นามสกุล และอีเมลให้ครบถ้วน";
            ViewBag.Branches = _db.Branches.ToList();
            ViewBag.Roles = _db.Roles.ToList();
            return View(user);
        }

        string trimmedEmail = email.Trim();
```

#### 10.3 ตัวอย่างโค้ด View (`Views/Admin/EditUser.cshtml`)
```html
@using PrivateGym.Models
@model PrivateGym.Models.User
@{
    ViewData["Title"] = "แก้ไขข้อมูลสมาชิก";
    Layout = "~/Views/Shared/Admin/_AdminLayout.cshtml";
    var branches = ViewBag.Branches as List<Branch> ?? new List<Branch>();
    var roles = ViewBag.Roles as List<Role> ?? new List<Role>();
    char initialChar = !string.IsNullOrWhiteSpace(Model.FullName) ? Model.FullName.TrimStart("คุณ".ToCharArray()).Trim().FirstOrDefault() : 'U';
}

<style>
    .ep-label {
        font-size: 12px !important;
        font-weight: 500;
        color: #a1a1aa !important;
        margin-bottom: 6px;
        display: block;
    }
    .ep-input {
        min-height: 38px;
        background: #09090b !important;
        border: 1px solid #27272a !important;
        border-radius: 8px !important;
        padding: 8px 12px !important;
        color: #fafafa !important;
        font-size: 13px !important;
    }
    .ep-input:focus {
        border-color: #e50914 !important;
        box-shadow: 0 0 0 2px rgba(229, 9, 20, 0.16) !important;
        outline: none;
    }
    .ep-input-readonly {
        min-height: 38px;
        background: #111114 !important;
```

#### 10.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Admin/EditUser` ที่นี่)*


### 11. หน้า `ToggleUserStatus`
#### 11.1 Controller Action (`AdminController.ToggleUserStatus(int id, string? returnAction = "UserList")`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
[HttpPost]
    public IActionResult ToggleUserStatus(int id, string? returnAction = "UserList")
    {
        var user = _db.Users.FirstOrDefault(u => u.UserId == id);
        if (user != null)
        {
            if (user.Status == "Inactive" || user.Status == "Suspended" || user.Status == "โดนลบแล้ว")
            {
                user.Status = "Active";
                TempData["SuccessMessage"] = $"เปิดการใช้งานบัญชี #{id} ({user.FullName}) สำเร็จ (สถานะ: Active)";
            }
            else
            {
                user.Status = "Inactive";
                TempData["SuccessMessage"] = $"ปิดการใช้งานบัญชี #{id} ({user.FullName}) สำเร็จ (สถานะ: Inactive)";
            }
            _db.SaveChanges();
        }
        return RedirectToAction(returnAction ?? "UserList");
    }

    [HttpPost]
    public IActionResult DeleteUser(int id, string? returnAction = "UserList")
    {
        var user = _db.Users
```


### 12. หน้า `DeleteUser`
#### 12.1 Controller Action (`AdminController.DeleteUser(int id, string? returnAction = "UserList")`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
[HttpPost]
    public IActionResult DeleteUser(int id, string? returnAction = "UserList")
    {
        var user = _db.Users
            .Include(u => u.Bookings)
            .Include(u => u.CheckIns)
            .Include(u => u.MemberSubscriptions)
            .Include(u => u.Payments)
            .Include(u => u.Trainer)
            .FirstOrDefault(u => u.UserId == id);

        if (user != null)
        {
            string userName = user.FullName;
            if (user.Bookings != null && user.Bookings.Any()) _db.Bookings.RemoveRange(user.Bookings);
            if (user.CheckIns != null && user.CheckIns.Any()) _db.CheckIns.RemoveRange(user.CheckIns);
            if (user.MemberSubscriptions != null && user.MemberSubscriptions.Any()) _db.MemberSubscriptions.RemoveRange(user.MemberSubscriptions);
            if (user.Payments != null && user.Payments.Any()) _db.Payments.RemoveRange(user.Payments);
            if (user.Trainer != null) _db.Trainers.Remove(user.Trainer);

            _db.Users.Remove(user);
            _db.SaveChanges();

            TempData["SuccessMessage"] = $"ลบข้อมูลผู้ใช้งาน #{id} ({userName}) ออกจากระบบสำเร็จเรียบร้อยแล้ว";
        }
```


### 13. หน้า `GetUserDetails`
#### 13.1 Controller Action (`AdminController.GetUserDetails(int id)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
[HttpGet]
    public IActionResult GetUserDetails(int id)
    {
        var user = _db.Users
            .Include(u => u.Role)
            .Include(u => u.HomeBranch)
            .Include(u => u.MemberSubscriptions)
                .ThenInclude(ms => ms.Package)
            .Include(u => u.Payments)
            .FirstOrDefault(u => u.UserId == id);

        if (user == null) return NotFound();

        var activeSub = user.MemberSubscriptions.OrderByDescending(s => s.SubscriptionId).FirstOrDefault();

        return Json(new
        {
            userId = user.UserId,
            fullName = user.FullName,
            email = user.Email,
            phone = user.Phone,
            role = user.Role?.RoleName ?? "Member",
            branch = user.HomeBranch?.BranchName ?? "-",
            packageName = activeSub?.Package?.PackageName ?? "-",
            remainingPods = activeSub?.RemainingPods ?? 0,
```


### 14. หน้า `Staff`
#### 14.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.User>`

#### 14.2 Controller Action (`AdminController.Staff`)
```csharp
public IActionResult Staff(string? search = "")
    {
        Csi402dbContext.EnsureAllBranchesPodsAndTrainersSeeded(_db);
        ViewData["Username"] = "Admin";

        var staffUsers = _db.Users
            .Include(u => u.HomeBranch)
            .Include(u => u.Role)
            .Where(u => (u.Role != null && u.Role.RoleName == "Staff"))
            .OrderBy(u => u.UserId)
            .ToList();

        if (!string.IsNullOrWhiteSpace(search))
        {
            string q = search.Trim().ToLower();
            staffUsers = staffUsers.Where(u =>
                (u.FullName?.ToLower().Contains(q) ?? false) ||
                (u.Email?.ToLower().Contains(q) ?? false) ||
                (u.Phone?.ToLower().Contains(q) ?? false) ||
                (u.HomeBranch?.BranchName?.ToLower().Contains(q) ?? false)).ToList();
        }

        // ดึงบันทึกส่งเวรจริงที่พนักงานบันทึกจากหน้า Staff
        var handoverLogs = new List<Dictionary<string, string>>();
        try
```

#### 14.3 ตัวอย่างโค้ด View (`Views/Admin/Staff.cshtml`)
```html
@model List<PrivateGym.Models.User>
@using PrivateGym.Models
@{
    ViewData["Title"] = "จัดการบุคลากรและเจ้าหน้าที่ (Staff Management)";
    Layout = "~/Views/Shared/Admin/_AdminLayout.cshtml";

    var staffList = Model ?? new List<User>();
    var branches = ViewBag.Branches as List<Branch> ?? new List<Branch>();
    var handoverLogs = ViewBag.HandoverLogs as List<Dictionary<string, string>> ?? new List<Dictionary<string, string>>();
    string search = ViewBag.Search ?? "";
    int activeStaffCount = staffList.Count(u => u.Status != "Inactive" && u.Status != "Suspended");
    int maintPods = ViewBag.MaintPodsCount ?? 0;
}

<div class="adm-page">
    <div class="adm-page-head">
        <div>
            <h1 class="adm-page-title">จัดการบุคลากรและเจ้าหน้าที่ (Staff Management)</h1>
            <p class="adm-page-sub">รายชื่อพนักงานประจำเคาน์เตอร์สาขา และบันทึกส่งเวรจริงที่เชื่อมกับหน้า Staff</p>
        </div>
        <button type="button" class="st-btn-primary" data-bs-toggle="modal" data-bs-target="#addStaffModal">+ เพิ่มพนักงานใหม่ (Add Staff)</button>
    </div>

    @if (TempData["SuccessMessage"] != null)
    {
        <div class="alert alert-success" style="background: rgba(16, 185, 129, 0.14); border: 1px solid rgba(16, 185, 129, 0.35); color: #fafafa; border-radius: 10px; padding: 12px 16px; margin-bottom: 16px; font-size: 13px;">
            @TempData["SuccessMessage"]
        </div>
    }
    @if (TempData["ErrorMessage"] != null)
    {
        <div class="alert alert-danger" style="background: rgba(239, 68, 68, 0.14); border: 1px solid rgba(239, 68, 68, 0.35); color: #fafafa; border-radius: 10px; padding: 12px 16px; margin-bottom: 16px; font-size: 13px;">
            @TempData["ErrorMessage"]
        </div>
    }
```

#### 14.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Admin/Staff` ที่นี่)*


### 15. หน้า `AddStaff`
#### 15.1 Controller Action (`AdminController.AddStaff(string fullName, string email, string phone, int branchId, string password)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult AddStaff(string fullName, string email, string phone, int branchId, string password)
    {
        string trimmedEmail = (email ?? "").Trim();
        if (string.IsNullOrWhiteSpace(trimmedEmail) || _db.Users.Any(u => u.Email == trimmedEmail))
        {
            TempData["ErrorMessage"] = "อีเมลนี้มีอยู่ในระบบแล้วหรือไม่ถูกต้อง";
            return RedirectToAction("Staff");
        }

        var staffUser = new User
        {
            FullName = string.IsNullOrWhiteSpace(fullName) ? trimmedEmail.Split('@')[0] : fullName.Trim(),
            Email = trimmedEmail,
            Phone = string.IsNullOrWhiteSpace(phone) ? "0800000000" : phone.Trim(),
            PasswordHash = PasswordHelper.HashPassword(new User(), string.IsNullOrWhiteSpace(password) ? "123456" : password),
            RoleId = _db.Roles.FirstOrDefault(r => r.RoleName == "Staff")?.RoleId ?? 3,
            HomeBranchId = branchId > 0 ? branchId : (_db.Branches.FirstOrDefault()?.BranchId ?? 1),
            Status = "Active",
            CreatedAt = DateTime.Now
        };
        _db.Users.Add(staffUser);
        _db.SaveChanges();
        TempData["SuccessMessage"] = $"เพิ่มพนักงาน {staffUser.FullName} เข้าระบบเรียบร้อยแล้ว";
        return RedirectToAction("Staff");
    }
```


### 16. หน้า `Trainers`
#### 16.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.Trainer>`

#### 16.2 Controller Action (`AdminController.Trainers`)
```csharp
public IActionResult Trainers(string? search = "")
    {
        Csi402dbContext.EnsureAllBranchesPodsAndTrainersSeeded(_db);
        ViewData["Username"] = "Admin";

        var trainers = _db.Trainers
            .Include(t => t.User)
                .ThenInclude(u => u!.HomeBranch)
            .Include(t => t.Bookings)
            .OrderBy(t => t.TrainerId)
            .ToList();

        if (!string.IsNullOrWhiteSpace(search))
        {
            string q = search.Trim().ToLower();
            trainers = trainers.Where(t =>
                (t.User?.FullName?.ToLower().Contains(q) ?? false) ||
                (t.Specialty?.ToLower().Contains(q) ?? false) ||
                (t.User?.HomeBranch?.BranchName?.ToLower().Contains(q) ?? false)).ToList();
        }

        ViewBag.Search = search ?? "";
        ViewBag.Branches = _db.Branches.OrderBy(b => b.BranchId).ToList();
        return View(trainers);
    }
```

#### 16.3 ตัวอย่างโค้ด View (`Views/Admin/Trainers.cshtml`)
```html
@model List<PrivateGym.Models.Trainer>
@using PrivateGym.Models
@{
    ViewData["Title"] = "บริหารจัดการเทรนเนอร์และโค้ช (Trainers & Coaches)";
    Layout = "~/Views/Shared/Admin/_AdminLayout.cshtml";

    var trainers = Model ?? new List<Trainer>();
    var branches = ViewBag.Branches as List<Branch> ?? new List<Branch>();
    string search = ViewBag.Search ?? "";

    int totalCompletedSessions = trainers.Sum(t => t.Bookings?.Count(b => b.Status == "Completed") ?? 0);
    int totalActiveBookings = trainers.Sum(t => t.Bookings?.Count(b => b.Status == "Confirmed") ?? 0);
    decimal totalEstimatedPayout = trainers.Sum(t => (t.Bookings?.Count(b => b.Status == "Completed") ?? 0) * (t.HourlyRate ?? 1500m));
}

<div class="adm-page">
    <div class="adm-page-head">
        <div>
            <h1 class="adm-page-title">บริหารจัดการเทรนเนอร์และโค้ช (Trainers &amp; Coaches)</h1>
            <p class="adm-page-sub">ทำเนียบโค้ช ตรวจสอบจำนวนเซสชันที่สอนสำเร็จ และปรับเรทค่าสอนจริง (ซิงค์กับหน้า Trainer ทันที)</p>
        </div>
        <button type="button" class="st-btn-primary" data-bs-toggle="modal" data-bs-target="#addTrainerModal">+ ลงทะเบียนโค้ชใหม่ (Add Coach)</button>
    </div>

    @if (TempData["SuccessMessage"] != null)
    {
        <div class="alert alert-success" style="background: rgba(16, 185, 129, 0.14); border: 1px solid rgba(16, 185, 129, 0.35); color: #fafafa; border-radius: 10px; padding: 12px 16px; margin-bottom: 16px; font-size: 13px;">
            @TempData["SuccessMessage"]
        </div>
    }
    @if (TempData["ErrorMessage"] != null)
    {
        <div class="alert alert-danger" style="background: rgba(239, 68, 68, 0.14); border: 1px solid rgba(239, 68, 68, 0.35); color: #fafafa; border-radius: 10px; padding: 12px 16px; margin-bottom: 16px; font-size: 13px;">
            @TempData["ErrorMessage"]
        </div>
```

#### 16.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Admin/Trainers` ที่นี่)*


### 17. หน้า `AddTrainer`
#### 17.1 Controller Action (`AdminController.AddTrainer(string fullName, string email, string phone, int branchId, string specialty, decimal hourlyRate, string password)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult AddTrainer(string fullName, string email, string phone, int branchId, string specialty, decimal hourlyRate, string password)
    {
        string trimmedEmail = (email ?? "").Trim();
        if (string.IsNullOrWhiteSpace(trimmedEmail) || _db.Users.Any(u => u.Email == trimmedEmail))
        {
            TempData["ErrorMessage"] = "อีเมลนี้มีอยู่ในระบบแล้วหรือไม่ถูกต้อง";
            return RedirectToAction("Trainers");
        }

        var coachUser = new User
        {
            FullName = string.IsNullOrWhiteSpace(fullName) ? trimmedEmail.Split('@')[0] : fullName.Trim(),
            Email = trimmedEmail,
            Phone = string.IsNullOrWhiteSpace(phone) ? "0800000000" : phone.Trim(),
            PasswordHash = PasswordHelper.HashPassword(new User(), string.IsNullOrWhiteSpace(password) ? "123456" : password),
            RoleId = _db.Roles.FirstOrDefault(r => r.RoleName == "Trainer")?.RoleId ?? 4,
            HomeBranchId = branchId > 0 ? branchId : (_db.Branches.FirstOrDefault()?.BranchId ?? 1),
            Status = "Active",
            CreatedAt = DateTime.Now
        };
        _db.Users.Add(coachUser);
        _db.SaveChanges();

        _db.Trainers.Add(new Trainer
        {
```


### 18. หน้า `UpdateTrainerRate`
#### 18.1 Controller Action (`AdminController.UpdateTrainerRate(int trainerId, decimal hourlyRate, string? specialty)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult UpdateTrainerRate(int trainerId, decimal hourlyRate, string? specialty)
    {
        var trainer = _db.Trainers.Include(t => t.User).FirstOrDefault(t => t.TrainerId == trainerId);
        if (trainer != null)
        {
            trainer.HourlyRate = hourlyRate > 0 ? hourlyRate : 1000m;
            if (!string.IsNullOrWhiteSpace(specialty))
            {
                trainer.Specialty = specialty.Trim();
            }
            _db.SaveChanges();
            TempData["SuccessMessage"] = $"อัปเดตเรทค่าสอนและความเชี่ยวชาญของ {trainer.User?.FullName} เรียบร้อยแล้ว";
        }
        return RedirectToAction("Trainers");
    }

    // ================================================================
    // 5. PACKAGES & PODS MANAGEMENT (/Admin/Packages)
    // ================================================================
    public IActionResult Packages()
    {
        Csi402dbContext.EnsureAllBranchesPodsAndTrainersSeeded(_db);
        ViewData["Username"] = "Admin";

        var packages = _db.Packages.OrderBy(p => p.Price).ToList();
```


### 19. หน้า `Packages`
#### 19.1 ViewModel / Model ที่ใช้
- `(ใช้ ViewBag / Model จาก Controller)`

#### 19.2 Controller Action (`AdminController.Packages`)
```csharp
public IActionResult Packages()
    {
        Csi402dbContext.EnsureAllBranchesPodsAndTrainersSeeded(_db);
        ViewData["Username"] = "Admin";

        var packages = _db.Packages.OrderBy(p => p.Price).ToList();
        var pods = _db.Pods.Include(p => p.Branch).OrderBy(p => p.BranchId).ThenBy(p => p.PodName).ToList();
        var subCounts = _db.MemberSubscriptions
            .Where(s => s.Status == "Active")
            .GroupBy(s => s.PackageId)
            .ToDictionary(g => g.Key, g => g.Count());

        ViewBag.Packages = packages;
        ViewBag.Pods = pods;
        ViewBag.SubCounts = subCounts;
        ViewBag.TotalActiveSubs = _db.MemberSubscriptions.Count(s => s.Status == "Active");
        ViewBag.TotalRevenue = _db.Payments.Where(p => p.Status == "Success").Sum(p => (decimal?)p.Amount) ?? 0m;
        return View();
    }

    [HttpPost]
    [ValidateAntiForgeryToken]
    public IActionResult CreatePackage(string packageName, decimal price, int durationDays, int podQuota, int ptQuota, int inBodyQuota, bool isVip = false)
    {
        if (!string.IsNullOrWhiteSpace(packageName))
```

#### 19.3 ตัวอย่างโค้ด View (`Views/Admin/Packages.cshtml`)
```html
@using PrivateGym.Models
@{
    ViewData["Title"] = "จัดการแพ็กเกจและสิทธิ์สมาชิก (Packages & Pods)";
    Layout = "~/Views/Shared/Admin/_AdminLayout.cshtml";

    var packages = ViewBag.Packages as List<Package> ?? new List<Package>();
    var pods = ViewBag.Pods as List<Pod> ?? new List<Pod>();
    var subCounts = ViewBag.SubCounts as Dictionary<int, int> ?? new Dictionary<int, int>();
    int totalActiveSubs = ViewBag.TotalActiveSubs ?? 0;
    decimal totalRev = ViewBag.TotalRevenue is decimal tr ? tr : 0m;
    int availPods = pods.Count(p => p.Status == "Available");
}

<style>
    .pkg-cards-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
        gap: 16px;
        margin-bottom: 24px;
    }
    .pkg-card {
        background: #09090b;
        border: 1px solid #27272a;
        border-radius: 14px;
        padding: 20px;
        display: flex;
        flex-direction: column;
        gap: 12px;
    }
    .pkg-card.vip {
        border-color: rgba(229, 9, 20, 0.55);
        background: linear-gradient(180deg, rgba(229, 9, 20, 0.08) 0%, #09090b 100%);
    }
</style>

```

#### 19.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Admin/Packages` ที่นี่)*


### 20. หน้า `CreatePackage`
#### 20.1 Controller Action (`AdminController.CreatePackage(string packageName, decimal price, int durationDays, int podQuota, int ptQuota, int inBodyQuota, bool isVip = false)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult CreatePackage(string packageName, decimal price, int durationDays, int podQuota, int ptQuota, int inBodyQuota, bool isVip = false)
    {
        if (!string.IsNullOrWhiteSpace(packageName))
        {
            _db.Packages.Add(new Package
            {
                PackageName = packageName.Trim(),
                Price = price > 0 ? price : 3500m,
                DurationDays = durationDays > 0 ? durationDays : 30,
                PodQuota = Math.Max(0, podQuota),
                PtQuota = Math.Max(0, ptQuota),
                InBodyQuota = Math.Max(0, inBodyQuota),
                IsVip = isVip
            });
            _db.SaveChanges();
            TempData["SuccessMessage"] = $"สร้างแพ็กเกจใหม่ {packageName.Trim()} สำเร็จเรียบร้อยแล้ว";
        }
        return RedirectToAction("Packages");
    }

    [HttpPost]
    public IActionResult UpdatePackage(int packageId, decimal price, int durationDays, int podQuota, int ptQuota, int inBodyQuota)
    {
        var pkg = _db.Packages.FirstOrDefault(p => p.PackageId == packageId);
        if (pkg != null)
```


### 21. หน้า `UpdatePackage`
#### 21.1 Controller Action (`AdminController.UpdatePackage(int packageId, decimal price, int durationDays, int podQuota, int ptQuota, int inBodyQuota)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
[HttpPost]
    public IActionResult UpdatePackage(int packageId, decimal price, int durationDays, int podQuota, int ptQuota, int inBodyQuota)
    {
        var pkg = _db.Packages.FirstOrDefault(p => p.PackageId == packageId);
        if (pkg != null)
        {
            pkg.Price = price;
            pkg.DurationDays = durationDays > 0 ? durationDays : 30;
            pkg.PodQuota = podQuota;
            pkg.PtQuota = ptQuota;
            pkg.InBodyQuota = inBodyQuota;
            _db.SaveChanges();
            TempData["SuccessMessage"] = $"อัปเดตแพ็กเกจ {pkg.PackageName} เรียบร้อยแล้ว";
        }
        return RedirectToAction("Packages");
    }

    [HttpPost]
    public IActionResult TogglePodStatus(int podId)
    {
        var pod = _db.Pods.FirstOrDefault(p => p.PodId == podId);
        if (pod != null)
        {
            pod.Status = pod.Status == "Available" ? "Maintenance" : "Available";
            _db.SaveChanges();
```


### 22. หน้า `TogglePodStatus`
#### 22.1 Controller Action (`AdminController.TogglePodStatus(int podId)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
[HttpPost]
    public IActionResult TogglePodStatus(int podId)
    {
        var pod = _db.Pods.FirstOrDefault(p => p.PodId == podId);
        if (pod != null)
        {
            pod.Status = pod.Status == "Available" ? "Maintenance" : "Available";
            _db.SaveChanges();
            TempData["SuccessMessage"] = $"อัปเดตสถานะห้อง {pod.PodName} เป็น {pod.Status} เรียบร้อยแล้ว";
        }
        return RedirectToAction("Packages");
    }

    // ================================================================
    // 6. BOOKINGS MANAGEMENT (/Admin/Bookings)
    // ================================================================
    public IActionResult Bookings(string? status = "all", string? search = "")
    {
        Csi402dbContext.EnsureAllBranchesPodsAndTrainersSeeded(_db);
        ViewData["Username"] = "Admin";

        var allBookings = _db.Bookings
            .Include(b => b.User)
            .Include(b => b.Pod).ThenInclude(p => p!.Branch)
            .Include(b => b.Trainer).ThenInclude(t => t!.User)
```


### 23. หน้า `Bookings`
#### 23.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.Booking>`

#### 23.2 Controller Action (`AdminController.Bookings`)
```csharp
public IActionResult Bookings(string? status = "all", string? search = "")
    {
        Csi402dbContext.EnsureAllBranchesPodsAndTrainersSeeded(_db);
        ViewData["Username"] = "Admin";

        var allBookings = _db.Bookings
            .Include(b => b.User)
            .Include(b => b.Pod).ThenInclude(p => p!.Branch)
            .Include(b => b.Trainer).ThenInclude(t => t!.User)
            .Include(b => b.CheckIns)
            .Where(b => b.User != null && (b.User.Role != null && b.User.Role.RoleName == "Member"))
            .OrderByDescending(b => b.BookingDate)
            .ThenByDescending(b => b.StartTime)
            .ToList();

        ViewBag.TotalCount = allBookings.Count;
        ViewBag.ConfirmedCount = allBookings.Count(b => b.Status == "Confirmed");
        ViewBag.CompletedCount = allBookings.Count(b => b.Status == "Completed");
        ViewBag.CancelledCount = allBookings.Count(b => b.Status == "Cancelled");

        var filtered = allBookings.AsEnumerable();
        if (!string.IsNullOrWhiteSpace(status) && status != "all")
        {
            filtered = filtered.Where(b => b.Status == status);
        }
```

#### 23.3 ตัวอย่างโค้ด View (`Views/Admin/Bookings.cshtml`)
```html
@model List<PrivateGym.Models.Booking>
@using PrivateGym.Models
@{
    ViewData["Title"] = "จัดการและตรวจสอบรายการจองทั้งหมด (Bookings Management)";
    Layout = "~/Views/Shared/Admin/_AdminLayout.cshtml";

    var list = Model ?? new List<Booking>();
    var pods = ViewBag.Pods as List<Pod> ?? new List<Pod>();
    var activeCheckIns = ViewBag.ActiveCheckIns as List<CheckIn> ?? new List<CheckIn>();
    string status = ViewBag.FilterStatus as string ?? "all";
    string search = ViewBag.Search as string ?? "";

    int totalCount = ViewBag.TotalCount ?? list.Count;
    int confirmedCount = ViewBag.ConfirmedCount ?? 0;
    int completedCount = ViewBag.CompletedCount ?? 0;
    int cancelledCount = ViewBag.CancelledCount ?? 0;

    var firstBooking = list.FirstOrDefault();
}

<style>
    .bk-layout {
        display: grid;
        grid-template-columns: minmax(0, 1fr) 340px;
        gap: 18px;
        align-items: start;
    }
    .bk-row {
        cursor: pointer;
        transition: background-color 0.15s ease;
    }
    .bk-row.is-selected td {
        background: rgba(229, 9, 20, 0.08) !important;
    }
    .bk-inspector {
```

#### 23.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Admin/Bookings` ที่นี่)*


### 24. หน้า `CancelBookingAdmin`
#### 24.1 Controller Action (`AdminController.CancelBookingAdmin(int bookingId)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult CancelBookingAdmin(int bookingId)
    {
        var booking = _db.Bookings
            .Include(b => b.User)
                .ThenInclude(u => u!.MemberSubscriptions)
            .Include(b => b.CheckIns)
            .FirstOrDefault(b => b.BookingId == bookingId);

        if (booking != null && booking.Status == "Confirmed")
        {
            if (booking.CheckIns != null && booking.CheckIns.Any())
            {
                TempData["ErrorMessage"] = $"ไม่สามารถยกเลิกและคืนโควต้า #PG-{booking.BookingId:D5} ได้ เนื่องจากสมาชิกเช็กอินเข้าใช้งานแล้ว";
                return RedirectToAction("Bookings");
            }
            booking.Status = "Cancelled";
            var sub = booking.User?.MemberSubscriptions
                .Where(s => s.Status == "Active")
                .OrderByDescending(s => s.SubscriptionId)
                .FirstOrDefault();

            if (sub != null)
            {
                sub.RemainingPods += 1;
                if (booking.TrainerId.HasValue)
```


### 25. หน้า `CompleteBookingAdmin`
#### 25.1 Controller Action (`AdminController.CompleteBookingAdmin(int bookingId)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult CompleteBookingAdmin(int bookingId)
    {
        var booking = _db.Bookings
            .Include(b => b.User)
            .Include(b => b.CheckIns)
            .FirstOrDefault(b => b.BookingId == bookingId);

        if (booking != null && booking.Status != "Completed")
        {
            if (booking.CheckIns == null || !booking.CheckIns.Any())
            {
                _db.CheckIns.Add(new CheckIn
                {
                    BookingId = booking.BookingId,
                    UserId = booking.UserId,
                    CheckInTime = DateTime.Now.AddMinutes(-60),
                    CheckOutTime = DateTime.Now,
                    AccessMethod = "Admin_Desk"
                });
            }
            else
            {
                foreach (var ci in booking.CheckIns.Where(c => c.CheckOutTime == null))
                {
                    ci.CheckOutTime = DateTime.Now;
```


### 26. หน้า `Schedule`
#### 26.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.Booking>`

#### 26.2 Controller Action (`AdminController.Schedule`)
```csharp
public IActionResult Schedule(string? weekStart = null, string? date = null, string viewMode = "weekly", int branchId = 0, int trainerId = -1)
    {
        ViewData["Username"] = "Admin";

        var today = DateOnly.FromDateTime(DateTime.Today);
        DateOnly targetDate = today;
        if (viewMode == "daily" && !string.IsNullOrWhiteSpace(date) && DateOnly.TryParse(date, out var parsedDaily))
        {
            targetDate = parsedDaily;
        }
        else if (!string.IsNullOrWhiteSpace(weekStart) && DateOnly.TryParse(weekStart, out var parsedDate))
        {
            targetDate = parsedDate;
        }

        int diffToMonday = ((int)targetDate.DayOfWeek - (int)DayOfWeek.Monday + 7) % 7;
        var monday = targetDate.AddDays(-diffToMonday);
        var sunday = monday.AddDays(6);

        var query = _db.Bookings
            .Include(b => b.User)
            .Include(b => b.Pod)
                .ThenInclude(p => p!.Branch)
            .Include(b => b.Trainer)
                .ThenInclude(t => t!.User)
```

#### 26.3 ตัวอย่างโค้ด View (`Views/Admin/Schedule.cshtml`)
```html
@model List<PrivateGym.Models.Booking>
@using PrivateGym.Models
@{
    Layout = "~/Views/Shared/Admin/_AdminLayout.cshtml";
    ViewData["Title"] = "ตารางเวลา (Master Schedule)";

    string viewMode = ViewBag.ViewMode as string ?? "weekly";
    var selectedDate = ViewBag.SelectedDate is DateOnly sd ? sd : DateOnly.FromDateTime(DateTime.Today);
    string prevDay = selectedDate.AddDays(-1).ToString("yyyy-MM-dd");
    string nextDay = selectedDate.AddDays(1).ToString("yyyy-MM-dd");

    var monday = (DateOnly)(ViewBag.Monday ?? DateOnly.FromDateTime(DateTime.Today));
    var sunday = (DateOnly)(ViewBag.Sunday ?? monday.AddDays(6));
    string prevWeek = ViewBag.PrevWeek ?? monday.AddDays(-7).ToString("yyyy-MM-dd");
    string nextWeek = ViewBag.NextWeek ?? monday.AddDays(7).ToString("yyyy-MM-dd");

    int selectedBranchId = ViewBag.SelectedBranchId is int sb ? sb : 0;
    int selectedTrainerId = ViewBag.SelectedTrainerId is int st ? st : -1;

    var branches = ViewBag.Branches as List<Branch> ?? new List<Branch>();
    var trainers = ViewBag.Trainers as List<Trainer> ?? new List<Trainer>();
    var pods = ViewBag.Pods as List<Pod> ?? new List<Pod>();

    int doneCount = Model.Count(b => b.Status == "Completed");
    int liveCount = Model.Count(b => b.Status != "Completed" && b.CheckIns != null && b.CheckIns.Any(c => c.CheckOutTime == null));
    int pendingCount = Model.Count(b => b.Status == "Confirmed" && (b.CheckIns == null || !b.CheckIns.Any(c => c.CheckOutTime == null)));
    int ptCount = Model.Count(b => b.TrainerId != null);
    int soloCount = Model.Count(b => b.TrainerId == null);

    var today = DateOnly.FromDateTime(DateTime.Today);
    var nowTime = TimeOnly.FromDateTime(DateTime.Now);

    string[] dayLabels = new[] { "จ.", "อ.", "พ.", "พฤ.", "ศ.", "ส.", "อา." };

    var timeRows = new[]
```

#### 26.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Admin/Schedule` ที่นี่)*


### 27. หน้า `Promotions`
#### 27.1 Controller Action (`AdminController.Promotions()`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult Promotions() => RedirectToAction("Packages");

    // ================================================================
    // 7. CHECK-IN LOGS (/Admin/CheckIn)
    // ================================================================
    public IActionResult CheckIn(string? search = "")
    {
        ViewData["Username"] = "Admin";
        var checkIns = _db.CheckIns
            .Include(c => c.User)
            .Include(c => c.Booking)
                .ThenInclude(b => b!.Pod)
                    .ThenInclude(p => p!.Branch)
            .OrderByDescending(c => c.CheckInTime)
            .ToList();

        ViewBag.TotalCheckIns = checkIns.Count;
        ViewBag.TodayCheckIns = checkIns.Count(c => c.CheckInTime.HasValue && c.CheckInTime.Value.Date == DateTime.Today);
        ViewBag.ActiveInRoom = checkIns.Count(c => c.CheckOutTime == null);

        if (!string.IsNullOrWhiteSpace(search))
        {
            string q = search.Trim().ToLower();
            checkIns = checkIns.Where(c =>
                (c.User?.FullName?.ToLower().Contains(q) ?? false) ||
```


### 28. หน้า `CheckIn`
#### 28.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.CheckIn>`

#### 28.2 Controller Action (`AdminController.CheckIn`)
```csharp
public IActionResult CheckIn(string? search = "")
    {
        ViewData["Username"] = "Admin";
        var checkIns = _db.CheckIns
            .Include(c => c.User)
            .Include(c => c.Booking)
                .ThenInclude(b => b!.Pod)
                    .ThenInclude(p => p!.Branch)
            .OrderByDescending(c => c.CheckInTime)
            .ToList();

        ViewBag.TotalCheckIns = checkIns.Count;
        ViewBag.TodayCheckIns = checkIns.Count(c => c.CheckInTime.HasValue && c.CheckInTime.Value.Date == DateTime.Today);
        ViewBag.ActiveInRoom = checkIns.Count(c => c.CheckOutTime == null);

        if (!string.IsNullOrWhiteSpace(search))
        {
            string q = search.Trim().ToLower();
            checkIns = checkIns.Where(c =>
                (c.User?.FullName?.ToLower().Contains(q) ?? false) ||
                (c.Booking?.Pod?.PodName?.ToLower().Contains(q) ?? false) ||
                ($"#ci-{c.CheckInId:D5}".Contains(q))).ToList();
        }

        ViewBag.Search = search ?? "";
```

#### 28.3 ตัวอย่างโค้ด View (`Views/Admin/CheckIn.cshtml`)
```html
@model List<PrivateGym.Models.CheckIn>
@using PrivateGym.Models
@{
    ViewData["Title"] = "มอนิเตอร์การเช็กอินและประวัติการเข้าใช้ (Check-in Monitor)";
    Layout = "~/Views/Shared/Admin/_AdminLayout.cshtml";

    var list = Model ?? new List<CheckIn>();
    var pendingBookings = ViewBag.PendingBookings as List<Booking> ?? new List<Booking>();
    string search = ViewBag.Search ?? "";
    int totalCheckIns = ViewBag.TotalCheckIns ?? list.Count;
    int todayCheckIns = ViewBag.TodayCheckIns ?? 0;
    int activeInRoom = ViewBag.ActiveInRoom ?? 0;
}

<style>
    .ci-layout {
        display: grid;
        grid-template-columns: minmax(0, 1fr) 340px;
        gap: 18px;
        align-items: start;
    }
    .ci-desk {
        background: #09090b;
        border: 1px solid #27272a;
        border-radius: 12px;
        padding: 18px;
        position: sticky;
        top: 76px;
    }
    @@media (max-width: 1180px) {
        .ci-layout { grid-template-columns: 1fr; }
        .ci-desk { position: static; }
    }
</style>

```

#### 28.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Admin/CheckIn` ที่นี่)*


### 29. หน้า `ManualCheckIn`
#### 29.1 Controller Action (`AdminController.ManualCheckIn(int bookingId)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult ManualCheckIn(int bookingId)
    {
        var booking = _db.Bookings
            .Include(b => b.User)
            .Include(b => b.Pod)
            .Include(b => b.CheckIns)
            .FirstOrDefault(b => b.BookingId == bookingId);

        if (booking != null && booking.Status == "Confirmed" && !booking.CheckIns.Any())
        {
            if (booking.User?.Status == "Suspended" || booking.User?.Status == "Inactive")
            {
                TempData["ErrorMessage"] = $"ไม่สามารถเช็กอินให้ {booking.User?.FullName} ได้ เนื่องจากบัญชีถูกระงับอยู่";
                return RedirectToAction("CheckIn");
            }
            if (booking.Pod?.Status != "Available")
            {
                TempData["ErrorMessage"] = $"ไม่สามารถเช็กอินได้ เนื่องจากห้อง {booking.Pod?.PodName} อยู่ในสถานะปิดปรับปรุง";
                return RedirectToAction("CheckIn");
            }
            _db.CheckIns.Add(new CheckIn
            {
                BookingId = booking.BookingId,
                UserId = booking.UserId,
                CheckInTime = DateTime.Now,
```


### 30. หน้า `ManualCheckOut`
#### 30.1 Controller Action (`AdminController.ManualCheckOut(int checkInId)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult ManualCheckOut(int checkInId)
    {
        var ci = _db.CheckIns
            .Include(c => c.User)
            .Include(c => c.Booking)
            .FirstOrDefault(c => c.CheckInId == checkInId);

        if (ci != null && !ci.CheckOutTime.HasValue)
        {
            ci.CheckOutTime = DateTime.Now;
            if (ci.Booking != null && ci.Booking.Status == "Confirmed")
            {
                ci.Booking.Status = "Completed";
            }
            _db.SaveChanges();
            TempData["SuccessMessage"] = $"เช็กเอาต์สมาชิก {ci.User?.FullName} เรียบร้อยแล้ว";
        }
        return RedirectToAction("CheckIn");
    }

    // ================================================================
    // 8. PAYMENTS & BILLING LEDGER (/Admin/Payments)
    // ================================================================
    public IActionResult Payments(string? status = "all", string? search = "")
    {
```


### 31. หน้า `Payments`
#### 31.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.Payment>`

#### 31.2 Controller Action (`AdminController.Payments`)
```csharp
public IActionResult Payments(string? status = "all", string? search = "")
    {
        ViewData["Username"] = "Admin";
        var allPayments = _db.Payments
            .Include(p => p.User)
            .Include(p => p.Package)
            .OrderByDescending(p => p.PaymentDate)
            .ThenByDescending(p => p.PaymentId)
            .ToList();

        var successList = allPayments.Where(p => p.Status == "Success").ToList();
        ViewBag.TotalRevenue = successList.Sum(p => p.Amount);
        ViewBag.PromptPayRevenue = successList.Where(p => (p.PaymentMethod ?? "").Contains("PromptPay", StringComparison.OrdinalIgnoreCase) || (p.PaymentMethod ?? "").Contains("QR", StringComparison.OrdinalIgnoreCase)).Sum(p => p.Amount);
        ViewBag.CardAndBankRevenue = ViewBag.TotalRevenue - ViewBag.PromptPayRevenue;
        ViewBag.PendingRevenue = allPayments.Where(p => p.Status == "Pending").Sum(p => p.Amount);
        ViewBag.PendingCount = allPayments.Count(p => p.Status == "Pending");

        var filtered = allPayments.AsEnumerable();
        if (!string.IsNullOrWhiteSpace(status) && status != "all")
        {
            filtered = filtered.Where(p => p.Status == status);
        }
        if (!string.IsNullOrWhiteSpace(search))
        {
            string q = search.Trim().ToLower();
```

#### 31.3 ตัวอย่างโค้ด View (`Views/Admin/Payments.cshtml`)
```html
@model List<PrivateGym.Models.Payment>
@using PrivateGym.Models
@{
    ViewData["Title"] = "จัดการธุรกรรมและการชำระเงิน (Payments & Billing Ledger)";
    Layout = "~/Views/Shared/Admin/_AdminLayout.cshtml";

    var list = Model ?? new List<Payment>();
    string status = ViewBag.FilterStatus as string ?? "all";
    string search = ViewBag.Search as string ?? "";

    decimal totalRev = ViewBag.TotalRevenue is decimal tr ? tr : 0m;
    decimal promptPayRev = ViewBag.PromptPayRevenue is decimal ppr ? ppr : 0m;
    decimal cardRev = ViewBag.CardAndBankRevenue is decimal cr ? cr : 0m;
    decimal pendingRev = ViewBag.PendingRevenue is decimal pr ? pr : 0m;
    int pendingCount = ViewBag.PendingCount ?? 0;

    var firstPay = list.FirstOrDefault();
    decimal firstVat = firstPay != null ? Math.Round(firstPay.Amount * 7m / 107m, 2) : 0m;
    decimal firstSub = firstPay != null ? firstPay.Amount - firstVat : 0m;
}

<style>
    .pay-layout {
        display: grid;
        grid-template-columns: minmax(0, 1fr) 340px;
        gap: 18px;
        align-items: start;
    }
    .pay-row {
        cursor: pointer;
        transition: background-color 0.15s ease;
    }
    .pay-row.is-selected td {
        background: rgba(229, 9, 20, 0.08) !important;
    }
```

#### 31.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Admin/Payments` ที่นี่)*


### 32. หน้า `ApprovePayment`
#### 32.1 Controller Action (`AdminController.ApprovePayment(int paymentId)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult ApprovePayment(int paymentId)
    {
        var payment = _db.Payments
            .Include(p => p.User)
                .ThenInclude(u => u!.MemberSubscriptions)
            .Include(p => p.Package)
            .FirstOrDefault(p => p.PaymentId == paymentId);

        if (payment != null && payment.Status != "Success")
        {
            payment.Status = "Success";
            payment.PaymentDate = DateTime.Now;

            if (payment.User != null && payment.Package != null)
            {
                if ((payment.SlipReference ?? "").StartsWith("RENEW-", StringComparison.OrdinalIgnoreCase))
                {
                    ApplySubscriptionRenewal(_db, payment.User, payment.Package);
                    payment.SlipReference = $"INV-RENEW-{DateTime.Now:yyyyMMdd}-PAY{payment.PaymentId:D4}";
                }
                else
                {
                    var sub = payment.User.MemberSubscriptions
                        .OrderByDescending(s => s.SubscriptionId)
                        .FirstOrDefault(s => s.PackageId == payment.PackageId);
```


### 33. หน้า `RejectPayment`
#### 33.1 Controller Action (`AdminController.RejectPayment(int paymentId)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult RejectPayment(int paymentId)
    {
        var payment = _db.Payments.FirstOrDefault(p => p.PaymentId == paymentId);
        if (payment != null)
        {
            var today = DateOnly.FromDateTime(DateTime.Today);
            var scheduledSub = _db.MemberSubscriptions
                .Where(s => s.UserId == payment.UserId &&
                            s.PackageId == payment.PackageId &&
                            s.Status == "Active" &&
                            s.StartDate > today)
                .OrderByDescending(s => s.SubscriptionId)
                .FirstOrDefault();
            if (scheduledSub != null)
            {
                _db.MemberSubscriptions.Remove(scheduledSub);
            }

            payment.Status = "Failed";
            _db.SaveChanges();
            TempData["SuccessMessage"] = $"ปฏิเสธรายการชำระเงิน #PAY-{payment.PaymentId:D5} เรียบร้อยแล้ว";
        }
        return RedirectToAction("Payments");
    }

```


### 34. หน้า `Reports`
#### 34.1 ViewModel / Model ที่ใช้
- `(ใช้ ViewBag / Model จาก Controller)`

#### 34.2 Controller Action (`AdminController.Reports`)
```csharp
public IActionResult Reports()
    {
        Csi402dbContext.EnsureAllBranchesPodsAndTrainersSeeded(_db);
        ViewData["Username"] = "Admin";

        ViewBag.TotalMembers = _db.Users.Count(u => (u.Role != null && u.Role.RoleName == "Member"));
        ViewBag.TotalTrainers = _db.Trainers.Count();
        ViewBag.TotalBookings = _db.Bookings.Count(b => b.User != null && (b.User.Role != null && b.User.Role.RoleName == "Member"));
        ViewBag.CompletedBookings = _db.Bookings.Count(b => b.Status == "Completed" && b.User != null && (b.User.Role != null && b.User.Role.RoleName == "Member"));
        ViewBag.TotalRevenue = _db.Payments.Where(p => p.Status == "Success").Sum(p => (decimal?)p.Amount) ?? 0m;

        ViewBag.Branches = _db.Branches
            .Include(b => b.Pods)
                .ThenInclude(p => p.Bookings)
            .ToList();

        ViewBag.Packages = _db.Packages
            .Include(p => p.MemberSubscriptions)
            .Include(p => p.Payments)
            .OrderBy(p => p.Price)
            .ToList();

        ViewBag.Trainers = _db.Trainers
            .Include(t => t.User)
                .ThenInclude(u => u!.HomeBranch)
```

#### 34.3 ตัวอย่างโค้ด View (`Views/Admin/Reports.cshtml`)
```html
@using PrivateGym.Models
@{
    ViewData["Title"] = "รายงานและการวิเคราะห์ธุรกิจ (Executive Reports)";
    Layout = "~/Views/Shared/Admin/_AdminLayout.cshtml";

    var branches = ViewBag.Branches as List<Branch> ?? new List<Branch>();
    var packages = ViewBag.Packages as List<Package> ?? new List<Package>();
    var trainers = ViewBag.Trainers as List<Trainer> ?? new List<Trainer>();

    decimal totalRev = ViewBag.TotalRevenue is decimal tr ? tr : 0m;
    int totalMembers = ViewBag.TotalMembers ?? 0;
    int totalBookings = ViewBag.TotalBookings ?? 0;
    int completedBookings = ViewBag.CompletedBookings ?? 0;
    int totalTrainers = ViewBag.TotalTrainers ?? 0;
    decimal arpu = totalMembers > 0 ? Math.Round(totalRev / totalMembers, 0) : 0m;
}

<div class="adm-page">
    <div class="adm-page-head">
        <div>
            <h1 class="adm-page-title">รายงานและการวิเคราะห์ธุรกิจ (Executive Reports)</h1>
            <p class="adm-page-sub">สรุปโครงสร้างรายได้ตามแพ็กเกจ สถิติการใช้งานห้องซ้อมแต่ละสาขา และประสิทธิภาพการสอนของเทรนเนอร์จากฐานข้อมูลจริง</p>
        </div>
        <a asp-controller="Admin" asp-action="ExportDashboardCsv" class="st-btn-primary">ส่งออกรายงาน CSV</a>
    </div>

    <div class="adm-kpi-4">
        <div class="adm-stat-card">
            <div class="adm-stat-lbl">TOTAL REVENUE (รายรับรวม)</div>
            <div class="adm-stat-val" style="color:#10b981;">฿@totalRev.ToString("N0")</div>
            <div class="adm-stat-sub">ยอดชำระสำเร็จทั้งหมด</div>
        </div>
        <div class="adm-stat-card">
            <div class="adm-stat-lbl">REGISTERED MEMBERS</div>
            <div class="adm-stat-val">@totalMembers <span style="font-size:13px; color:#71717a; font-weight:400;">ท่าน</span></div>
```

#### 34.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Admin/Reports` ที่นี่)*


### 35. หน้า `UsersAndRoles`
#### 35.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.Role>`

#### 35.2 Controller Action (`AdminController.UsersAndRoles`)
```csharp
public IActionResult UsersAndRoles(string? roleFilter = "all", string? search = "")
    {
        ViewData["Username"] = "Admin";
        var roles = _db.Roles.Include(r => r.Users).OrderBy(r => r.RoleId).ToList();
        var users = _db.Users
            .Include(u => u.Role)
            .Include(u => u.HomeBranch)
            .OrderBy(u => u.RoleId)
            .ThenByDescending(u => u.UserId)
            .ToList();

        if (!string.IsNullOrWhiteSpace(roleFilter) && roleFilter != "all" && int.TryParse(roleFilter, out int rId))
        {
            users = users.Where(u => u.RoleId == rId).ToList();
        }
        if (!string.IsNullOrWhiteSpace(search))
        {
            string q = search.Trim().ToLower();
            users = users.Where(u =>
                (u.FullName?.ToLower().Contains(q) ?? false) ||
                (u.Email?.ToLower().Contains(q) ?? false) ||
                (u.Role?.RoleName?.ToLower().Contains(q) ?? false)).ToList();
        }

        ViewBag.Users = users;
```

#### 35.3 ตัวอย่างโค้ด View (`Views/Admin/UsersAndRoles.cshtml`)
```html
@model List<PrivateGym.Models.Role>
@using PrivateGym.Models
@{
    ViewData["Title"] = "จัดการผู้ใช้งานและกำหนดสิทธิ์ (Users & Access Roles)";
    Layout = "~/Views/Shared/Admin/_AdminLayout.cshtml";

    var roles = Model ?? new List<Role>();
    var users = ViewBag.Users as List<User> ?? new List<User>();
    string roleFilter = ViewBag.RoleFilter ?? "all";
    string search = ViewBag.Search ?? "";
}

<div class="adm-page">
    <div class="adm-page-head">
        <div>
            <h1 class="adm-page-title">จัดการผู้ใช้งานและกำหนดสิทธิ์ (Users &amp; Access Roles)</h1>
            <p class="adm-page-sub">กำหนดบทบาทการเข้าถึงระบบ (RBAC) สำหรับ Admin, Staff, Trainer, Member และ Accountant ในฐานข้อมูลจริง</p>
        </div>
        <a asp-controller="Admin" asp-action="AddUser" class="st-btn-primary">+ สร้างบัญชีผู้ใช้ใหม่</a>
    </div>

    @if (TempData["SuccessMessage"] != null)
    {
        <div class="alert alert-success" style="background: rgba(16, 185, 129, 0.14); border: 1px solid rgba(16, 185, 129, 0.35); color: #fafafa; border-radius: 10px; padding: 12px 16px; margin-bottom: 16px; font-size: 13px;">
            @TempData["SuccessMessage"]
        </div>
    }

    <!-- Role Summary Cards -->
    <div class="row g-3 mb-4">
        @foreach (var r in roles)
        {
            <div class="col-md-4 col-lg">
                <div class="adm-stat-card h-100">
                    <div class="d-flex justify-content-between align-items-center mb-1">
```

#### 35.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Admin/UsersAndRoles` ที่นี่)*


### 36. หน้า `ChangeUserRole`
#### 36.1 Controller Action (`AdminController.ChangeUserRole(int userId, int roleId)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult ChangeUserRole(int userId, int roleId)
    {
        var user = _db.Users.FirstOrDefault(u => u.UserId == userId);
        var role = _db.Roles.FirstOrDefault(r => r.RoleId == roleId);
        if (user != null && role != null)
        {
            user.RoleId = role.RoleId;
            _db.SaveChanges();

            if (string.Equals(role.RoleName, "Trainer", StringComparison.OrdinalIgnoreCase) && !_db.Trainers.Any(t => t.UserId == user.UserId))
            {
                _db.Trainers.Add(new Trainer
                {
                    UserId = user.UserId,
                    Specialty = "Strength & Conditioning",
                    Bio = "Personal Trainer ประจำคลับ PrivateGym",
                    HourlyRate = 1500m
                });
                _db.SaveChanges();
            }

            TempData["SuccessMessage"] = $"เปลี่ยนบทบาทของคุณ {user.FullName} เป็น {role.RoleName} เรียบร้อยแล้ว";
        }
        return RedirectToAction("UsersAndRoles");
    }
```


### 37. หน้า `Settings`
#### 37.1 ViewModel / Model ที่ใช้
- `@model List<PrivateGym.Models.Branch>`

#### 37.2 Controller Action (`AdminController.Settings`)
```csharp
public IActionResult Settings()
    {
        Csi402dbContext.EnsureAllBranchesPodsAndTrainersSeeded(_db);
        ViewData["Username"] = "Admin";
        var branches = _db.Branches
            .Include(b => b.Pods)
            .Include(b => b.Users)
            .OrderBy(b => b.BranchId)
            .ToList();
        return View(branches);
    }

    [HttpPost]
    [ValidateAntiForgeryToken]
    public IActionResult UpdateBranch(int branchId, string branchName, string location)
    {
        var branch = _db.Branches.FirstOrDefault(b => b.BranchId == branchId);
        if (branch != null && !string.IsNullOrWhiteSpace(branchName))
        {
            branch.BranchName = branchName.Trim();
            branch.Location = string.IsNullOrWhiteSpace(location) ? branch.Location : location.Trim();
            _db.SaveChanges();
            TempData["SuccessMessage"] = $"อัปเดตข้อมูลสาขา {branch.BranchName} เรียบร้อยแล้ว";
        }
        return RedirectToAction("Settings");
```

#### 37.3 ตัวอย่างโค้ด View (`Views/Admin/Settings.cshtml`)
```html
@model List<PrivateGym.Models.Branch>
@using PrivateGym.Models
@{
    ViewData["Title"] = "ตั้งค่าระบบและสาขา (System & Branch Settings)";
    Layout = "~/Views/Shared/Admin/_AdminLayout.cshtml";

    var branches = Model ?? new List<Branch>();
}

<div class="adm-page">
    <div class="adm-page-head">
        <div>
            <h1 class="adm-page-title">ตั้งค่าระบบและจัดการสาขา (System &amp; Branch Settings)</h1>
            <p class="adm-page-sub">จัดการข้อมูลสาขาของ PrivateGym (ซิงค์กับหน้าจองสมาชิกและหน้า Staff ทันที) และตรวจสอบข้อกำหนดเวลาทำการ</p>
        </div>
        <button type="button" class="st-btn-primary" onclick="document.getElementById('newBranchBox').classList.toggle('d-none')">
            + เพิ่มสาขาใหม่
        </button>
    </div>

    @if (TempData["SuccessMessage"] != null)
    {
        <div class="alert alert-success" style="background: rgba(16, 185, 129, 0.14); border: 1px solid rgba(16, 185, 129, 0.35); color: #fafafa; border-radius: 10px; padding: 12px 16px; margin-bottom: 16px; font-size: 13px;">
            @TempData["SuccessMessage"]
        </div>
    }

    <!-- Add Branch Box -->
    <div id="newBranchBox" class="st-table-card d-none mb-4" style="padding:18px 20px;">
        <h3 style="font-size:14px; font-weight:600; color:#fafafa; margin:0 0 12px 0;">เพิ่มสาขาใหม่เข้าสู่ระบบ</h3>
        <form asp-controller="Admin" asp-action="AddBranch" method="post" class="row g-2 align-items-end">
            @Html.AntiForgeryToken()
            <div class="col-md-4">
                <label style="font-size:11.5px; color:#a1a1aa;">ชื่อสาขา</label>
                <input type="text" name="branchName" class="st-input w-100" placeholder="เช่น สาขาชิดลม" required />
```

#### 37.4 หน้า OUTPUT
*(วางรูปแคปหน้าจอ `/Admin/Settings` ที่นี่)*


### 38. หน้า `UpdateBranch`
#### 38.1 Controller Action (`AdminController.UpdateBranch(int branchId, string branchName, string location)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult UpdateBranch(int branchId, string branchName, string location)
    {
        var branch = _db.Branches.FirstOrDefault(b => b.BranchId == branchId);
        if (branch != null && !string.IsNullOrWhiteSpace(branchName))
        {
            branch.BranchName = branchName.Trim();
            branch.Location = string.IsNullOrWhiteSpace(location) ? branch.Location : location.Trim();
            _db.SaveChanges();
            TempData["SuccessMessage"] = $"อัปเดตข้อมูลสาขา {branch.BranchName} เรียบร้อยแล้ว";
        }
        return RedirectToAction("Settings");
    }

    [HttpPost]
    [ValidateAntiForgeryToken]
    public IActionResult AddBranch(string branchName, string location)
    {
        if (!string.IsNullOrWhiteSpace(branchName))
        {
            _db.Branches.Add(new Branch
            {
                BranchName = branchName.Trim(),
                Location = string.IsNullOrWhiteSpace(location) ? "กรุงเทพมหานคร" : location.Trim()
            });
            _db.SaveChanges();
```


### 39. หน้า `AddBranch`
#### 39.1 Controller Action (`AdminController.AddBranch(string branchName, string location)`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
public IActionResult AddBranch(string branchName, string location)
    {
        if (!string.IsNullOrWhiteSpace(branchName))
        {
            _db.Branches.Add(new Branch
            {
                BranchName = branchName.Trim(),
                Location = string.IsNullOrWhiteSpace(location) ? "กรุงเทพมหานคร" : location.Trim()
            });
            _db.SaveChanges();
            TempData["SuccessMessage"] = $"เพิ่มสาขาใหม่ {branchName.Trim()} เข้าสู่ระบบเรียบร้อยแล้ว";
        }
        return RedirectToAction("Settings");
    }

    [HttpGet]
    public IActionResult Logout()
    {
        return RedirectToAction("Index", "Home");
    }
}
```


### 40. หน้า `Logout`
#### 40.1 Controller Action (`AdminController.Logout()`) — *(Action ประมวลผล / Redirect / JSON)*
```csharp
[HttpGet]
    public IActionResult Logout()
    {
        return RedirectToAction("Index", "Home");
    }
}
```

