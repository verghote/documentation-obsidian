Extrait du code source de la page :

```html
<script>
  // Load the user's medical record
  fetch(`/api/patients/2`)
  .then(response => response.json())
  .then(data => {
     let html = '';
     if (data.role === 'admin') {
        html = `
         <div class="row">
         <div class="col-md-6">
           <p><strong>Name:</strong> ${data.patient_name}</p>
           <p><strong>Role:</strong> ${data.role}</p>
           <p><strong>Specialty:</strong> ${data.specialty}</p>
           <p><strong>License Number:</strong> ${data.license_number}</p>
        </div>
        <div class="col-md-6">
           <p><strong>Last Consultation:</strong> ${data.last_consultation}</p>
           <p><strong>Status:</strong> <span class="badge bg-success">${data.status}</span></p>
          <p><strong>Access Level:</strong> ${data.access_level}</p>
          <p><strong>Secret Note:</strong> <code>${data.secret_note}</code></p>
        </div>
        </div>
        `;
    } else {
        html = `
          <div class="row">
          <div class="col-md-6">
            <p><strong>Full Name:</strong> ${data.patient_name}</p>
            <p><strong>Date of Birth:</strong> ${data.date_of_birth}</p>
            <p><strong>Blood Type:</strong> ${data.blood_type}</p>
            <p><strong>Insurance Number:</strong> ${data.insurance_number}</p>
          </div>
          <div class="col-md-6">
            <p><strong>Allergies:</strong> ${data.allergies}</p>
            <p><strong>Medications:</strong> ${data.medications}</p>
            <p><strong>Last Consultation:</strong> ${data.last_consultation}</p>
            <p><strong>Next Appointment:</strong> ${data.next_appointment}</p>
         </div>
        </div>
      `;
    }
    document.getElementById("medical-record").innerHTML = html;
    })
    .catch(error => {
        document.getElementById("medical-record").innerHTML = '<div class="alert alert-danger">Error loading medical record</div>';
    });
</script>

```

Solution

Dans la Console du navigateur

```javascript
fetch('/api/patients/1', { credentials: 'include' })
  .then(r => r.json())
  .then(console.log);

{id: 1, last_consultation: '2025-07-04', license_number: 'MED-2025-001', patient_name: 'Dr. Marie Dubois', role: 'admin', …}

 id: 1
 last_consultation: "2025-07-04"
 license_number: "MED-2025-001"
 patient_name: "Dr. Marie Dubois"
 role: "admin"
 secret_note: "RM{957699eeb189ba39c83f78910078e00a}"
 specialty: "Cardiology"
 status: "Active"
 [[Prototype]]: Object
```

1. {id: 1, last_consultation: '2025-07-04', license_number: 'MED-2025-001', patient_name: 'Dr. Marie Dubois', role: 'admin', …}

2. id: 1
3. last_consultation: "2025-07-04"
4. license_number: "MED-2025-001"
5. patient_name: "Dr. Marie Dubois"
6. role: "admin"
7. secret_note: "RM{957699eeb189ba39c83f78910078e00a}"
8. specialty: "Cardiology"
9. status: "Active"
10. [[Prototype]]: Object