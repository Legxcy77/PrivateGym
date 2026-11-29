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

## ส่วนที่ 6: รายละเอียดโค้ดทุก Controller และ Action ทั้งหมดในระบบ


### Public Website (`HomeController`)

#### 1. Action: `Index()`
- **View ที่ใช้:** `Views/Home/Index.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Home/Index` ที่นี่)*

#### 2. Action: `Packages()`
- **View ที่ใช้:** `Views/Home/Packages.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Home/Packages` ที่นี่)*

#### 3. Action: `Facilities()`
- **View ที่ใช้:** `Views/Home/Facilities.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Home/Facilities` ที่นี่)*

#### 4. Action: `Trainers()`
- **View ที่ใช้:** `Views/Home/Trainers.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Home/Trainers` ที่นี่)*

#### 5. Action: `Contact()`
- **View ที่ใช้:** `Views/Home/Contact.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Home/Contact` ที่นี่)*

#### 6. Action: `BookTrial(string fullName, string phone, string email, string branch, string? returnAction = "Index")`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Home/BookTrial` ที่นี่)*

#### 7. Action: `Privacy()`
- **View ที่ใช้:** `Views/Home/Privacy.cshtml`
- **Controller Action:**
```csharp
public IActionResult Privacy()
    {
        return View();
    }
}
```
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Home/Privacy` ที่นี่)*


### Customer Portal (`CustomerController`)

#### 1. Action: `Index(string? email, string? fullName, string? membershipPackage, string? homeBranch)`
- **View ที่ใช้:** `Views/Customer/Index.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Customer/Index` ที่นี่)*

#### 2. Action: `EditProfile(string? email, int? id)`
- **View ที่ใช้:** `Views/Customer/EditProfile.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Customer/EditProfile` ที่นี่)*

#### 3. Action: `EditProfile(User data, string? newPassword)`
- **View ที่ใช้:** `Views/Customer/EditProfile.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Customer/EditProfile` ที่นี่)*

#### 4. Action: `BookSession(string? email)`
- **View ที่ใช้:** `Views/Customer/BookSession.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Customer/BookSession` ที่นี่)*

#### 5. Action: `BookSession(BookSessionViewModel form)`
- **View ที่ใช้:** `Views/Customer/BookSession.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Customer/BookSession` ที่นี่)*

#### 6. Action: `CheckSlots(int podId, string? date, int? trainerId)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Customer/CheckSlots` ที่นี่)*

#### 7. Action: `MyBookings(string? email, string? tab = "upcoming")`
- **View ที่ใช้:** `Views/Customer/MyBookings.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Customer/MyBookings` ที่นี่)*

#### 8. Action: `CheckInSession(int bookingId, string? email)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Customer/CheckInSession` ที่นี่)*

#### 9. Action: `CheckOutSession(int bookingId, string? email)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Customer/CheckOutSession` ที่นี่)*

#### 10. Action: `RescheduleBooking(int bookingId, string newDate, string newTimeSlot, string? email)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Customer/RescheduleBooking` ที่นี่)*

#### 11. Action: `CancelBooking(int bookingId, string? email)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Customer/CancelBooking` ที่นี่)*

#### 12. Action: `MyPackages(string? email)`
- **View ที่ใช้:** `Views/Customer/MyPackages.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Customer/MyPackages` ที่นี่)*

#### 13. Action: `TopUpQuota(string? email, string addonType, string paymentMethod = "", string changeMode = "next_cycle", string? slipRef = "")`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Customer/TopUpQuota` ที่นี่)*

#### 14. Action: `CancelScheduledPlan(string? email)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Customer/CancelScheduledPlan` ที่นี่)*

#### 15. Action: `PayScheduledPlanNow(string? email, string paymentMethod = "", string? slipRef = "")`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Customer/PayScheduledPlanNow` ที่นี่)*

#### 16. Action: `UpdatePaymentMethod(string? email, string paymentMethod)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Customer/UpdatePaymentMethod` ที่นี่)*

#### 17. Action: `ServiceHistory(string? email, string? filter = "all")`
- **View ที่ใช้:** `Views/Customer/ServiceHistory.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Customer/ServiceHistory` ที่นี่)*

#### 18. Action: `Support(string? email)`
- **View ที่ใช้:** `Views/Customer/Support.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Customer/Support` ที่นี่)*

#### 19. Action: `Profile(string? email)`
- **View ที่ใช้:** `Views/Customer/Profile.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Customer/Profile` ที่นี่)*

#### 20. Action: `Settings(string? email)`
- **View ที่ใช้:** `Views/Customer/Settings.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Customer/Settings` ที่นี่)*

#### 21. Action: `DeleteAccount(int userId)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Customer/DeleteAccount` ที่นี่)*


### Staff Portal (`StaffController`)

#### 1. Action: `Index(string? email, string? tab = "today", string? search = "", int? branchId = null)`
- **View ที่ใช้:** `Views/Staff/Index.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Staff/Index` ที่นี่)*

#### 2. Action: `AddHandoverNote(string note, string? email, string? tab, int? branchId)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Staff/AddHandoverNote` ที่นี่)*

#### 3. Action: `CheckInMember(int bookingId, string? email)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Staff/CheckInMember` ที่นี่)*

#### 4. Action: `CheckOutMember(int bookingId, string? email)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Staff/CheckOutMember` ที่นี่)*

#### 5. Action: `Pods(string? email)`
- **View ที่ใช้:** `Views/Staff/Pods.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Staff/Pods` ที่นี่)*

#### 6. Action: `LockPodSlot(int podId, string date, string startTime, string? reason, string? email)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Staff/LockPodSlot` ที่นี่)*

#### 7. Action: `UnlockPodSlot(int bookingId, string? email)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Staff/UnlockPodSlot` ที่นี่)*

#### 8. Action: `TogglePodStatus(int podId, string? reason, string? email)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Staff/TogglePodStatus` ที่นี่)*

#### 9. Action: `Members(string? email, string? search = "")`
- **View ที่ใช้:** `Views/Staff/Members.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Staff/Members` ที่นี่)*

#### 10. Action: `History(string? email)`
- **View ที่ใช้:** `Views/Staff/History.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Staff/History` ที่นี่)*

#### 11. Action: `Schedule(string? date, string? viewMode, int? branchId, string? email)`
- **View ที่ใช้:** `Views/Staff/Schedule.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Staff/Schedule` ที่นี่)*


### Trainer Portal (`TrainerController`)

#### 1. Action: `Index(string? email, int? selectedBookingId = null)`
- **View ที่ใช้:** `Views/Trainer/Index.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Trainer/Index` ที่นี่)*

#### 2. Action: `SaveWorkoutLog(int bookingId,
        string? email,
        string? exercisesJson,
        string? primaryMovement,
        string? setsSummary,
        string? topLoad,
        string? rpe,
        string? feedbackNote,
        bool completeNow = false)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Trainer/SaveWorkoutLog` ที่นี่)*

#### 3. Action: `CompleteSession(int bookingId, string? email)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Trainer/CompleteSession` ที่นี่)*

#### 4. Action: `Schedule(string? email, string? weekStart = null)`
- **View ที่ใช้:** `Views/Trainer/Schedule.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Trainer/Schedule` ที่นี่)*

#### 5. Action: `Availability(string? email)`
- **View ที่ใช้:** `Views/Trainer/Availability.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Trainer/Availability` ที่นี่)*

#### 6. Action: `SaveWeeklyAvailability(string? email, int[]? activeDays, string[]? selectedSlots)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Trainer/SaveWeeklyAvailability` ที่นี่)*

#### 7. Action: `AddDateOverride(string? email, string blockDate, string blockType, string? timeWindow, string reason)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Trainer/AddDateOverride` ที่นี่)*

#### 8. Action: `DeleteDateOverride(string? email, string overrideId)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Trainer/DeleteDateOverride` ที่นี่)*

#### 9. Action: `Clients(string? email, string? search = "", string? statusFilter = "all")`
- **View ที่ใช้:** `Views/Trainer/Clients.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Trainer/Clients` ที่นี่)*

#### 10. Action: `History(string? email, string? filter = "all", string? search = "")`
- **View ที่ใช้:** `Views/Trainer/History.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Trainer/History` ที่นี่)*

#### 11. Action: `ExportHistoryCsv(string? email)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Trainer/ExportHistoryCsv` ที่นี่)*

#### 12. Action: `Profile(string? email)`
- **View ที่ใช้:** `Views/Trainer/Profile.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Trainer/Profile` ที่นี่)*

#### 13. Action: `UpdateProfile(int trainerId, string? email, string? fullName, string? phone, string? specialty, string? bio, string? credentialsJson)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Trainer/UpdateProfile` ที่นี่)*


### Accountant Portal (`AccountantController`)

#### 1. Action: `Index(string? email)`
- **View ที่ใช้:** `Views/Accountant/Index.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Accountant/Index` ที่นี่)*

#### 2. Action: `Payments(string? email, string? status = "all", string? method = "all", string? search = "")`
- **View ที่ใช้:** `Views/Accountant/Payments.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Accountant/Payments` ที่นี่)*

#### 3. Action: `ApprovePayment(int paymentId, string? email)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Accountant/ApprovePayment` ที่นี่)*

#### 4. Action: `RejectPayment(int paymentId, string? email)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Accountant/RejectPayment` ที่นี่)*

#### 5. Action: `TaxInvoices(string? email, string? search = "", string? taxOnly = "all")`
- **View ที่ใช้:** `Views/Accountant/TaxInvoices.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Accountant/TaxInvoices` ที่นี่)*

#### 6. Action: `Subscriptions(string? email, string? filter = "all")`
- **View ที่ใช้:** `Views/Accountant/Subscriptions.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Accountant/Subscriptions` ที่นี่)*


### Admin Portal (`AdminController`)

#### 1. Action: `Index(string? search, string? status, string? pkg)`
- **View ที่ใช้:** `Views/Admin/Index.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/Index` ที่นี่)*

#### 2. Action: `UserList(string? search, string? status, string? pkg, string? tab = "all", int page = 1, int pageSize = 10)`
- **View ที่ใช้:** `Views/Admin/UserList.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/UserList` ที่นี่)*

#### 3. Action: `Members(string? search, string? status, string? pkg, string? tab = "all")`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/Members` ที่นี่)*

#### 4. Action: `RenewMemberSubscription(int userId,
        int packageId = 0,
        string paymentMethod = "Cash",
        string paymentMode = "instant",
        string? slipRef = "",
        string? returnAction = "UserList")`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/RenewMemberSubscription` ที่นี่)*

#### 5. Action: `AdjustMemberQuota(int userId, int addPods, int addPt, int addInBody, string reason)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/AdjustMemberQuota` ที่นี่)*

#### 6. Action: `ExportDashboardCsv()`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/ExportDashboardCsv` ที่นี่)*

#### 7. Action: `AddUser()`
- **View ที่ใช้:** `Views/Admin/AddUser.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/AddUser` ที่นี่)*

#### 8. Action: `AddUser(string firstName, string lastName, string email,
                                 string phone, string role, string password,
                                 int? homeBranchId, string? gender, decimal? height,
                                 decimal? weight, string? experienceLevel, string? fitnessGoal)`
- **View ที่ใช้:** `Views/Admin/AddUser.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/AddUser` ที่นี่)*

#### 9. Action: `EditUser(int id)`
- **View ที่ใช้:** `Views/Admin/EditUser.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/EditUser` ที่นี่)*

#### 10. Action: `EditUser(int userId, string fullName, string email,
                                  string phone, string? role, string? password,
                                  int? homeBranchId, string? gender, decimal? height,
                                  decimal? weight, string? experienceLevel, string? fitnessGoal,
                                  string? taxId, string? billingAddress)`
- **View ที่ใช้:** `Views/Admin/EditUser.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/EditUser` ที่นี่)*

#### 11. Action: `ToggleUserStatus(int id, string? returnAction = "UserList")`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/ToggleUserStatus` ที่นี่)*

#### 12. Action: `DeleteUser(int id, string? returnAction = "UserList")`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/DeleteUser` ที่นี่)*

#### 13. Action: `GetUserDetails(int id)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/GetUserDetails` ที่นี่)*

#### 14. Action: `Staff(string? search = "")`
- **View ที่ใช้:** `Views/Admin/Staff.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/Staff` ที่นี่)*

#### 15. Action: `AddStaff(string fullName, string email, string phone, int branchId, string password)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/AddStaff` ที่นี่)*

#### 16. Action: `Trainers(string? search = "")`
- **View ที่ใช้:** `Views/Admin/Trainers.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/Trainers` ที่นี่)*

#### 17. Action: `AddTrainer(string fullName, string email, string phone, int branchId, string specialty, decimal hourlyRate, string password)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/AddTrainer` ที่นี่)*

#### 18. Action: `UpdateTrainerRate(int trainerId, decimal hourlyRate, string? specialty)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/UpdateTrainerRate` ที่นี่)*

#### 19. Action: `Packages()`
- **View ที่ใช้:** `Views/Admin/Packages.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/Packages` ที่นี่)*

#### 20. Action: `CreatePackage(string packageName, decimal price, int durationDays, int podQuota, int ptQuota, int inBodyQuota, bool isVip = false)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/CreatePackage` ที่นี่)*

#### 21. Action: `UpdatePackage(int packageId, decimal price, int durationDays, int podQuota, int ptQuota, int inBodyQuota)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/UpdatePackage` ที่นี่)*

#### 22. Action: `TogglePodStatus(int podId)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/TogglePodStatus` ที่นี่)*

#### 23. Action: `Bookings(string? status = "all", string? search = "")`
- **View ที่ใช้:** `Views/Admin/Bookings.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/Bookings` ที่นี่)*

#### 24. Action: `CancelBookingAdmin(int bookingId)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/CancelBookingAdmin` ที่นี่)*

#### 25. Action: `CompleteBookingAdmin(int bookingId)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/CompleteBookingAdmin` ที่นี่)*

#### 26. Action: `Schedule(string? weekStart = null, string? date = null, string viewMode = "weekly", int branchId = 0, int trainerId = -1)`
- **View ที่ใช้:** `Views/Admin/Schedule.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/Schedule` ที่นี่)*

#### 27. Action: `Promotions()`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/Promotions` ที่นี่)*

#### 28. Action: `CheckIn(string? search = "")`
- **View ที่ใช้:** `Views/Admin/CheckIn.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/CheckIn` ที่นี่)*

#### 29. Action: `ManualCheckIn(int bookingId)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/ManualCheckIn` ที่นี่)*

#### 30. Action: `ManualCheckOut(int checkInId)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/ManualCheckOut` ที่นี่)*

#### 31. Action: `Payments(string? status = "all", string? search = "")`
- **View ที่ใช้:** `Views/Admin/Payments.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/Payments` ที่นี่)*

#### 32. Action: `ApprovePayment(int paymentId)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/ApprovePayment` ที่นี่)*

#### 33. Action: `RejectPayment(int paymentId)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/RejectPayment` ที่นี่)*

#### 34. Action: `Reports()`
- **View ที่ใช้:** `Views/Admin/Reports.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/Reports` ที่นี่)*

#### 35. Action: `UsersAndRoles(string? roleFilter = "all", string? search = "")`
- **View ที่ใช้:** `Views/Admin/UsersAndRoles.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/UsersAndRoles` ที่นี่)*

#### 36. Action: `ChangeUserRole(int userId, int roleId)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/ChangeUserRole` ที่นี่)*

#### 37. Action: `Settings()`
- **View ที่ใช้:** `Views/Admin/Settings.cshtml`
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/Settings` ที่นี่)*

#### 38. Action: `UpdateBranch(int branchId, string branchName, string location)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/UpdateBranch` ที่นี่)*

#### 39. Action: `AddBranch(string branchName, string location)`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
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
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/AddBranch` ที่นี่)*

#### 40. Action: `Logout()`
- **View ที่ใช้:** (Redirect / JSON / Partial)
- **Controller Action:**
```csharp
[HttpGet]
    public IActionResult Logout()
    {
        return RedirectToAction("Index", "Home");
    }
}
```
- **หน้า OUTPUT:** *(วางรูปแคปหน้าจอ `/Admin/Logout` ที่นี่)*
