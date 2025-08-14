#!/usr/bin/env python3
"""
generate_healthcare_dataset.py

Creates ONE flat CSV with 5,000 visit-level rows for a healthcare domain.
- Includes 25 DIMENSIONS (each with ID + Name) repeated across rows (foreign-key style).
- Simulates patient revisits (same PatientID on multiple visits).
- Simulates role switching (Doctor also Staff; Staff acting as Doctor sometimes).

Output: healthcare_dataset.csv
"""

import csv
import random
from datetime import datetime, timedelta
from faker import Faker

# -----------------------------
# CONFIG
# -----------------------------
SEED = 42
TOTAL_ROWS = 5000                 # number of visit rows
UNIQUE_PATIENTS = 3200            # ensures revisits
UNIQUE_DOCTORS = 180
UNIQUE_STAFF = 300
UNIQUE_BEDS = 450
UNIQUE_EQUIPMENT = 220
UNIQUE_MEDICINES = 400

P_DOCTOR_ALSO_STAFF = 0.12        # ~12% visits where doctor is also staff
P_STAFF_ACTING_AS_DOCTOR = 0.08   # ~8% visits where a staff acts as doctor
P_ADMISSION = 0.35                # ~35% are admissions (others OPD)
P_DISCHARGE_SAME_DAY = 0.65       # for admitted, chance of same-day discharge
START_DATE = datetime(2023, 1, 1)
END_DATE = datetime(2025, 8, 1)

random.seed(SEED)
faker = Faker()
Faker.seed(SEED)

# -----------------------------
# MASTER DIMENSIONS (25 total)
# Each is a list of (ID, Name)
# -----------------------------
def make_pairs(prefix, names):
    return [(i+1, n) for i, n in enumerate(names)]

Gender = make_pairs("Gender", ["Male", "Female", "Other"])
States = make_pairs("State", [
    "Maharashtra","Karnataka","Gujarat","Delhi","Tamil Nadu","Telangana","West Bengal","Rajasthan",
    "Madhya Pradesh","Uttar Pradesh","Punjab","Haryana","Kerala","Bihar","Odisha"
])
Cities = make_pairs("City", [
    "Mumbai","Pune","Nagpur","Bengaluru","Mysuru","Ahmedabad","Surat","Delhi","Chennai","Hyderabad",
    "Kolkata","Jaipur","Indore","Lucknow","Chandigarh","Kochi","Patna","Bhubaneswar"
])
Education = make_pairs("Education", ["MBBS","MD","MS","DNB","BAMS","BHMS","MCh","DM","PhD"])
Specialization = make_pairs("Specialization", [
    "General Medicine","Cardiology","Orthopedics","Neurology","Pediatrics","Dermatology",
    "ENT","Gynecology","Oncology","Gastroenterology","Psychiatry","Pulmonology","Nephrology"
])
EmploymentType = make_pairs("EmploymentType", ["Permanent","Visiting","Contract"])
Shift = make_pairs("Shift", ["Morning","Evening","Night"])
StaffRole = make_pairs("StaffRole", ["Nurse","Receptionist","Technician","Pharmacist","Cleaner","Security","Admin","Doctor"])
Department = make_pairs("Department", [
    "Emergency","ICU","General Ward","OPD","Radiology","Pathology","Surgery","Cardiology",
    "Orthopedics","Pediatrics","Gynecology","Oncology","Neurology"
])
BedType = make_pairs("BedType", ["ICU","General","Private","Semi-Private","Pediatric"])
BedStatus = make_pairs("BedStatus", ["Occupied","Available","Maintenance","Reserved"])
EquipmentType = make_pairs("EquipmentType", ["MRI","CT Scan","X-Ray","Ventilator","ECG","Ultrasound","Infusion Pump","Defibrillator","Surgical Light"])
EquipmentCondition = make_pairs("EquipmentCondition", ["Good","Needs Repair","Out of Service","Replaced"])
MedicineUsage = make_pairs("MedicineUsage", ["Fever","Headache","Stomach Pain","Cold & Cough","Infection","Hypertension","Diabetes","Body Pain"])
DosageStrength = make_pairs("DosageStrength", ["50 mg","100 mg","200 mg","250 mg","500 mg"])
MedicineType = make_pairs("MedicineType", ["Tablet","Capsule","Injection","Insulin","Tonic","Syrup","Drops"])
MedicineBrand = make_pairs("MedicineBrand", ["Cipla","Sun Pharma","Dr. Reddy's","Pfizer","GSK","Abbott","Lupin","Aurobindo"])
MedicineCategory = make_pairs("MedicineCategory", ["Painkiller","Antibiotic","Antifungal","Antiviral","Antipyretic","Antihypertensive","Antidiabetic"])
MedicineColour = make_pairs("MedicineColour", ["White","Red","Blue","Green","Yellow","Pink","Orange"])
InsuranceProvider = make_pairs("InsuranceProvider", ["Star Health","ICICI Lombard","HDFC Ergo","New India","Bajaj Allianz","United India","SBI General"])
PaymentMethod = make_pairs("PaymentMethod", ["Cash","Card","UPI","Insurance"])
PaymentStatus = make_pairs("PaymentStatus", ["Paid","Pending","Partially Paid","Rejected"])
VisitReason = make_pairs("VisitReason", ["Check-up","Follow-up","Emergency","Surgery","Diagnosis","Vaccination","Therapy Session"])
Diagnosis = make_pairs("Diagnosis", [
    "Viral Fever","Migraine","Gastritis","Fracture","Asthma","Hypertension","Diabetes","Dermatitis",
    "Otitis Media","Anemia","COVID-19","Pneumonia","UTI"
])
TestType = make_pairs("TestType", ["Blood Test","X-Ray","MRI","CT Scan","ECG","Ultrasound","Urine Test","Spirometry"])

# 25 DIMENSIONS:
DIMENSIONS = {
    "Gender": Gender,
    "State": States,
    "City": Cities,
    "Education": Education,
    "Specialization": Specialization,
    "EmploymentType": EmploymentType,
    "Shift": Shift,
    "StaffRole": StaffRole,
    "Department": Department,
    "BedType": BedType,
    "BedStatus": BedStatus,
    "EquipmentType": EquipmentType,
    "EquipmentCondition": EquipmentCondition,
    "MedicineUsage": MedicineUsage,
    "DosageStrength": DosageStrength,
    "MedicineType": MedicineType,
    "MedicineBrand": MedicineBrand,
    "MedicineCategory": MedicineCategory,
    "MedicineColour": MedicineColour,
    "InsuranceProvider": InsuranceProvider,
    "PaymentMethod": PaymentMethod,
    "PaymentStatus": PaymentStatus,
    "VisitReason": VisitReason,
    "Diagnosis": Diagnosis,
    "TestType": TestType
}

# -----------------------------
# Helpers
# -----------------------------
def pick(pairs):
    return random.choice(pairs)

def random_date(start, end):
    # random datetime between start and end
    delta = end - start
    return start + timedelta(days=random.randint(0, delta.days),
                             seconds=random.randint(0, 86399))

def days_between(a, b):
    return (b - a).days

# Prebuild entity ID pools (Patients, Doctors, Staff, Beds, Equipment, Medicines)
def make_code(prefix, n, width=5):
    return [f"{prefix}{str(i+1).zfill(width)}" for i in range(n)]

PatientIDs = make_code("PAT", UNIQUE_PATIENTS)
DoctorIDs = make_code("DOC", UNIQUE_DOCTORS)
StaffIDs = make_code("STF", UNIQUE_STAFF)
BedIDs = make_code("BED", UNIQUE_BEDS)
EquipmentIDs = make_code("EQP", UNIQUE_EQUIPMENT)
MedicineIDs = make_code("MED", UNIQUE_MEDICINES)

# Some names to attach to doctors & staff for realism
DoctorProfiles = [
    {
        "DoctorID": d,
        "Name": f"Dr. {faker.first_name()} {faker.last_name()}",
        "Gender": pick(Gender),
        "Education": pick(Education),
        "Specialization": pick(Specialization),
        "EmploymentType": pick(EmploymentType),
        "Shift": pick(Shift),
        "State": pick(States),
        "City": pick(Cities),
        "YearsExp": random.randint(1, 35),
        "Phone": faker.msisdn(),
        "Email": faker.email()
    }
    for d in DoctorIDs
]

StaffProfiles = [
    {
        "StaffID": s,
        "FirstName": faker.first_name(),
        "LastName": faker.last_name(),
        "Gender": pick(Gender),
        "Role": pick(StaffRole),
        "Department": pick(Department),
        "Shift": pick(Shift),
        "EmploymentType": pick(EmploymentType),
        "State": pick(States),
        "City": pick(Cities),
        "YearsExp": random.randint(0, 30),
        "Phone": faker.msisdn(),
        "Email": faker.email(),
        "JoinDate": faker.date_between(start_date="-10y", end_date="today")
    }
    for s in StaffIDs
]

BedCatalog = [
    {
        "BedID": b,
        "BedType": pick(BedType),
        "BedStatus": pick(BedStatus),
        "WardNumber": random.randint(1, 20),
        "RoomNumber": random.randint(1, 200)
    }
    for b in BedIDs
]

EquipmentCatalog = [
    {
        "EquipmentID": e,
        "EquipmentType": pick(EquipmentType),
        "Condition": pick(EquipmentCondition),
        "Manufacturer": faker.company(),
        "SerialNumber": faker.bothify(text="SN-????-#####"),
        "WarrantyExpiry": faker.date_between(start_date="+6m", end_date="+5y"),
        "Price": round(random.uniform(50000, 5000000), 2),
        "Department": pick(Department)
    }
    for e in EquipmentIDs
]

MedicineCatalog = [
    {
        "MedicineID": m,
        "Name": random.choice(["Paracetamol","Amoxicillin","Azithromycin","Ibuprofen","Metformin",
                               "Amlodipine","Omeprazole","Cough Syrup","Insulin Glargine","Vitamin D3"]),
        "Usage": pick(MedicineUsage),
        "DosageStrength": pick(DosageStrength),
        "Type": pick(MedicineType),
        "SizeML": random.choice([10, 20, 50, 100, 200]),
        "Colour": pick(MedicineColour),
        "Brand": pick(MedicineBrand),
        "Category": pick(MedicineCategory),
        "Price": round(random.uniform(5, 300), 2),
        "ExpiryDate": faker.date_between(start_date="+3m", end_date="+2y"),
        "Manufacturer": faker.company()
    }
    for m in MedicineIDs
]

# Map for quick lookups by ID
def index_by(items, key):
    return {it[key]: it for it in items}

DoctorsByID = index_by(DoctorProfiles, "DoctorID")
StaffByID = index_by(StaffProfiles, "StaffID")
BedByID = index_by(BedCatalog, "BedID")
EquipByID = index_by(EquipmentCatalog, "EquipmentID")
MedByID = index_by(MedicineCatalog, "MedicineID")

# -----------------------------
# Generate visit rows
# -----------------------------
rows = []

# Build a patient registry with demographics (to repeat across revisits)
PatientRegistry = {}
for pid in PatientIDs:
    PatientRegistry[pid] = {
        "PatientID": pid,
        "FirstName": faker.first_name(),
        "LastName": faker.last_name(),
        "Gender": pick(Gender),
        "DOB": faker.date_between(start_date="-90y", end_date="-1y"),
        "State": pick(States),
        "City": pick(Cities),
        "Phone": faker.msisdn(),
        "Email": faker.email(),
        "BloodGroup": random.choice(["A+","A-","B+","B-","AB+","AB-","O+","O-"])
    }

def choose_patient_id():
    # Weighted choice to cause revisits: some patients appear more often
    # We'll bias earlier patient IDs slightly higher
    # Simple approach: 60% from first 50%, 40% from rest
    cut = int(0.5 * UNIQUE_PATIENTS)
    if random.random() < 0.6:
        return random.choice(PatientIDs[:cut])
    return random.choice(PatientIDs[cut:])

def choose_visit_dates():
    visit_date = random_date(START_DATE, END_DATE)
    is_admit = random.random() < P_ADMISSION
    admit_date = visit_date if is_admit else None
    discharge_date = None
    if is_admit:
        if random.random() < P_DISCHARGE_SAME_DAY:
            discharge_date = admit_date
        else:
            discharge_date = admit_date + timedelta(days=random.randint(1, 14))
    return visit_date, is_admit, admit_date, discharge_date

for ridx in range(1, TOTAL_ROWS + 1):
    record_id = f"VIS{str(ridx).zfill(6)}"

    # Patient (revisits supported via choose_patient_id)
    pid = choose_patient_id()
    p = PatientRegistry[pid]

    # Doctor & Staff (with role-switch scenarios)
    doc_id = random.choice(DoctorIDs)
    stf_id = random.choice(StaffIDs)

    doctor_also_staff = (random.random() < P_DOCTOR_ALSO_STAFF)
    staff_acting_as_doctor = (random.random() < P_STAFF_ACTING_AS_DOCTOR)

    # If doctor is also staff, we can reuse the staff shift/role info meaningfully
    # (we still keep distinct IDs; flags indicate switching)
    doc = DoctorsByID[doc_id]
    stf = StaffByID[stf_id]

    # Bed, Equipment, Medicine selections
    bed_id = random.choice(BedIDs)
    bed = BedByID[bed_id]

    eqp_id = random.choice(EquipmentIDs)
    eqp = EquipByID[eqp_id]

    med_id = random.choice(MedicineIDs)
    med = MedByID[med_id]

    # Department for this visit (can differ from doctor's inherent dept)
    dept = pick(Department)

    # Dimensional picks for visit context
    visit_reason = pick(VisitReason)
    diagnosis = pick(Diagnosis)
    test_type = pick(TestType)
    payment_method = pick(PaymentMethod)
    payment_status = pick(PaymentStatus)
    insurance = pick(InsuranceProvider)

    # Dates & stay
    visit_dt, is_admit, admit_dt, discharge_dt = choose_visit_dates()

    # Charges (rough heuristic)
    base_visit = random.randint(200, 1200)
    test_charge = random.randint(0, 4000) if random.random() < 0.55 else 0
    bed_charge = 0
    if is_admit:
        stay_days = 1 if discharge_dt is None else max(1, days_between(admit_dt, discharge_dt)+1)
        bed_rate = {1: 2000, 2: 1000, 3: 500, 4: 800, 5: 700}[bed["BedType"][0]]  # keyed by BedTypeID
        bed_charge = stay_days * bed_rate
    medicine_charge = random.randint(50, 800)
    total_amount = base_visit + test_charge + bed_charge + medicine_charge

    paid_amount = total_amount
    if payment_status[1] == "Pending":
        paid_amount = random.randint(0, int(total_amount * 0.5))
    elif payment_status[1] == "Partially Paid":
        paid_amount = random.randint(int(total_amount * 0.4), int(total_amount * 0.9))
    elif payment_status[1] == "Rejected":
        paid_amount = 0

    # Assemble row
    row = {
        # Record & dates
        "RecordID": record_id,
        "VisitDate": visit_dt.date().isoformat(),
        "IsAdmission": int(is_admit),
        "AdmissionDate": admit_dt.date().isoformat() if admit_dt else "",
        "DischargeDate": discharge_dt.date().isoformat() if discharge_dt else "",

        # Patient (entity) + dimensions
        "PatientID": pid,
        "PatientFirstName": p["FirstName"],
        "PatientLastName": p["LastName"],
        "PatientGenderID": p["Gender"][0],
        "PatientGender": p["Gender"][1],
        "PatientDOB": p["DOB"].isoformat(),
        "PatientStateID": p["State"][0],
        "PatientState": p["State"][1],
        "PatientCityID": p["City"][0],
        "PatientCity": p["City"][1],
        "PatientPhone": p["Phone"],
        "PatientEmail": p["Email"],
        "PatientBloodGroup": p["BloodGroup"],

        # Doctor (entity) + dimensions (also staff flag)
        "DoctorID": doc["DoctorID"],
        "DoctorName": doc["Name"],
        "DoctorGenderID": doc["Gender"][0],
        "DoctorGender": doc["Gender"][1],
        "DoctorEducationID": doc["Education"][0],
        "DoctorEducation": doc["Education"][1],
        "DoctorSpecializationID": doc["Specialization"][0],
        "DoctorSpecialization": doc["Specialization"][1],
        "DoctorEmploymentTypeID": doc["EmploymentType"][0],
        "DoctorEmploymentType": doc["EmploymentType"][1],
        "DoctorShiftID": doc["Shift"][0],
        "DoctorShift": doc["Shift"][1],
        "DoctorStateID": doc["State"][0],
        "DoctorState": doc["State"][1],
        "DoctorCityID": doc["City"][0],
        "DoctorCity": doc["City"][1],
        "DoctorYearsExperience": doc["YearsExp"],
        "DoctorPhone": doc["Phone"],
        "DoctorEmail": doc["Email"],
        "IsDoctorAlsoStaff": int(doctor_also_staff),

        # Staff (entity) + dimensions (may act as doctor)
        "StaffID": stf["StaffID"],
        "StaffFirstName": stf["FirstName"],
        "StaffLastName": stf["LastName"],
        "StaffGenderID": stf["Gender"][0],
        "StaffGender": stf["Gender"][1],
        "StaffRoleID": stf["Role"][0],
        "StaffRole": stf["Role"][1],
        "StaffDepartmentID": stf["Department"][0],
        "StaffDepartment": stf["Department"][1],
        "StaffShiftID": stf["Shift"][0],
        "StaffShift": stf["Shift"][1],
        "StaffEmploymentTypeID": stf["EmploymentType"][0],
        "StaffEmploymentType": stf["EmploymentType"][1],
        "StaffStateID": stf["State"][0],
        "StaffState": stf["State"][1],
        "StaffCityID": stf["City"][0],
        "StaffCity": stf["City"][1],
        "StaffYearsExperience": stf["YearsExp"],
        "StaffPhone": stf["Phone"],
        "StaffEmail": stf["Email"],
        "IsStaffActingAsDoctor": int(staff_acting_as_doctor),

        # Department dimension (visit context)
        "DepartmentID": dept[0],
        "Department": dept[1],

        # Bed (entity) + bed dimensions
        "BedID": bed["BedID"],
        "BedTypeID": bed["BedType"][0],
        "BedType": bed["BedType"][1],
        "BedStatusID": bed["BedStatus"][0],
        "BedStatus": bed["BedStatus"][1],
        "WardNumber": bed["WardNumber"],
        "RoomNumber": bed["RoomNumber"],

        # Equipment (entity) + equipment dimensions
        "EquipmentID": eqp["EquipmentID"],
        "EquipmentTypeID": eqp["EquipmentType"][0],
        "EquipmentType": eqp["EquipmentType"][1],
        "EquipmentConditionID": eqp["Condition"][0],
        "EquipmentCondition": eqp["Condition"][1],
        "EquipmentManufacturer": eqp["Manufacturer"],
        "EquipmentSerialNumber": eqp["SerialNumber"],
        "EquipmentWarrantyExpiry": eqp["WarrantyExpiry"].isoformat(),
        "EquipmentDepartmentID": eqp["Department"][0],
        "EquipmentDepartment": eqp["Department"][1],
        "EquipmentPrice": eqp["Price"],

        # Medicine (entity) + medicine dimensions
        "MedicineID": med["MedicineID"],
        "MedicineName": med["Name"],
        "MedicineUsageID": med["Usage"][0],
        "MedicineUsage": med["Usage"][1],
        "DosageStrengthID": med["DosageStrength"][0],
        "DosageStrength": med["DosageStrength"][1],
        "MedicineTypeID": med["Type"][0],
        "MedicineType": med["Type"][1],
        "MedicineSizeML": med["SizeML"],
        "MedicineColourID": med["Colour"][0],
        "MedicineColour": med["Colour"][1],
        "MedicineBrandID": med["Brand"][0],
        "MedicineBrand": med["Brand"][1],
        "MedicineCategoryID": med["Category"][0],
        "MedicineCategory": med["Category"][1],
        "MedicinePrice": med["Price"],
        "MedicineExpiryDate": med["ExpiryDate"].isoformat(),
        "MedicineManufacturer": med["Manufacturer"],

        # Clinical & billing dimensions
        "VisitReasonID": visit_reason[0],
        "VisitReason": visit_reason[1],
        "DiagnosisID": diagnosis[0],
        "Diagnosis": diagnosis[1],
        "TestTypeID": test_type[0],
        "TestType": test_type[1],
        "InsuranceProviderID": insurance[0],
        "InsuranceProvider": insurance[1],
        "PaymentMethodID": payment_method[0],
        "PaymentMethod": payment_method[1],
        "PaymentStatusID": payment_status[0],
        "PaymentStatus": payment_status[1],
        "TotalAmount": total_amount,
        "PaidAmount": paid_amount
    }

    rows.append(row)

# -----------------------------
# Write CSV
# -----------------------------
FIELD_ORDER = [
    # record & dates
    "RecordID","VisitDate","IsAdmission","AdmissionDate","DischargeDate",

    # patient
    "PatientID","PatientFirstName","PatientLastName","PatientGenderID","PatientGender","PatientDOB",
    "PatientStateID","PatientState","PatientCityID","PatientCity","PatientPhone","PatientEmail","PatientBloodGroup",

    # doctor
    "DoctorID","DoctorName","DoctorGenderID","DoctorGender","DoctorEducationID","DoctorEducation",
    "DoctorSpecializationID","DoctorSpecialization","DoctorEmploymentTypeID","DoctorEmploymentType",
    "DoctorShiftID","DoctorShift","DoctorStateID","DoctorState","DoctorCityID","DoctorCity",
    "DoctorYearsExperience","DoctorPhone","DoctorEmail","IsDoctorAlsoStaff",

    # staff
    "StaffID","StaffFirstName","StaffLastName","StaffGenderID","StaffGender","StaffRoleID","StaffRole",
    "StaffDepartmentID","StaffDepartment","StaffShiftID","StaffShift","StaffEmploymentTypeID",
    "StaffEmploymentType","StaffStateID","StaffState","StaffCityID","StaffCity","StaffYearsExperience",
    "StaffPhone","StaffEmail","IsStaffActingAsDoctor",

    # department
    "DepartmentID","Department",

    # bed
    "BedID","BedTypeID","BedType","BedStatusID","BedStatus","WardNumber","RoomNumber",

    # equipment
    "EquipmentID","EquipmentTypeID","EquipmentType","EquipmentConditionID","EquipmentCondition",
    "EquipmentManufacturer","EquipmentSerialNumber","EquipmentWarrantyExpiry","EquipmentDepartmentID",
    "EquipmentDepartment","EquipmentPrice",

    # medicine
    "MedicineID","MedicineName","MedicineUsageID","MedicineUsage","DosageStrengthID","DosageStrength",
    "MedicineTypeID","MedicineType","MedicineSizeML","MedicineColourID","MedicineColour",
    "MedicineBrandID","MedicineBrand","MedicineCategoryID","MedicineCategory","MedicinePrice",
    "MedicineExpiryDate","MedicineManufacturer",

    # clinical & billing dims
    "VisitReasonID","VisitReason","DiagnosisID","Diagnosis","TestTypeID","TestType",
    "InsuranceProviderID","InsuranceProvider","PaymentMethodID","PaymentMethod",
    "PaymentStatusID","PaymentStatus","TotalAmount","PaidAmount"
]

OUTPUT_FILE = "healthcare_dataset.csv"
with open(OUTPUT_FILE, "w", newline="", encoding="utf-8") as f:
    writer = csv.DictWriter(f, fieldnames=FIELD_ORDER, extrasaction="ignore")
    writer.writeheader()
    writer.writerows(rows)

print(f"✅ Wrote {len(rows)} rows to {OUTPUT_FILE}")
