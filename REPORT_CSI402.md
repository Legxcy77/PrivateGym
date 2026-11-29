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
