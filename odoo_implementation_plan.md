# Umoor Sehhat Medical Case Tracking - Odoo v17 Implementation Plan

## 📋 Project Overview

**Client:** Umoor Sehhat
**System:** Medical Case Tracking & Management
**Platform:** Odoo v17 Community/Enterprise
**Timeline:** 8-12 weeks (estimated)

---

## 🎯 Core Objectives

1. ✅ Centralize all medical case data
2. ✅ Automate doctor assignment workflow
3. ✅ Real-time status tracking with notifications
4. ✅ Generate Istirshaad Araz documents automatically
5. ✅ Enable role-based access control
6. ✅ Provide comprehensive reporting dashboards

---

## 🏗️ Technical Architecture

### Module Structure

```
umoor_sehhat_medical/
├── __init__.py
├── __manifest__.py
├── models/
│   ├── __init__.py
│   ├── medical_case.py          # Main case model
│   ├── medical_category.py      # Case categories
│   ├── medical_doctor.py        # Doctor profiles
│   ├── case_activity_log.py    # Activity tracking
│   └── res_partner.py           # Patient extension
├── views/
│   ├── medical_case_views.xml
│   ├── medical_dashboard.xml
│   ├── medical_doctor_views.xml
│   └── medical_menus.xml
├── reports/
│   ├── istirshaad_araz_template.xml
│   ├── case_report_template.xml
│   └── medical_reports.xml
├── wizards/
│   ├── assign_doctor_wizard.py
│   ├── bulk_update_wizard.py
│   └── case_export_wizard.py
├── data/
│   ├── medical_categories.xml
│   ├── email_templates.xml
│   ├── whatsapp_templates.xml
│   └── ir_cron.xml
├── security/
│   ├── ir.model.access.csv
│   └── medical_security.xml
└── static/
    └── description/
        ├── icon.png
        └── index.html
```

---

## 📊 Database Models (Odoo ORM)

### 1. Medical Case Model (`medical.case`)

```python
class MedicalCase(models.Model):
    _name = 'medical.case'
    _description = 'Medical Case'
    _inherit = ['mail.thread', 'mail.activity.mixin']
    _order = 'create_date desc'

    # Basic Information
    name = fields.Char('Case ID', required=True, copy=False, 
                       default='New', readonly=True)
    patient_id = fields.Many2one('res.partner', 'Patient', 
                                 required=True, tracking=True)
    its_number = fields.Char('ITS Number', tracking=True)
    
    # Medical Details
    category_id = fields.Many2one('medical.category', 'Category', 
                                  required=True, tracking=True)
    priority = fields.Selection([
        ('low', 'Low'),
        ('normal', 'Normal'),
        ('urgent', 'Urgent')
    ], default='normal', required=True, tracking=True)
    
    chief_complaint = fields.Text('Chief Complaint', required=True)
    medical_history = fields.Text('Medical History')
    current_medications = fields.Text('Current Medications')
    
    # Assignment
    doctor_id = fields.Many2one('medical.doctor', 'Assigned Doctor', 
                                tracking=True)
    department_id = fields.Many2one('hr.department', 'Department')
    
    # Status Tracking
    state = fields.Selection([
        ('new', 'New'),
        ('assigned', 'Assigned to Doctor'),
        ('in_progress', 'In Progress'),
        ('completed', 'Completed'),
        ('cancelled', 'Cancelled')
    ], default='new', required=True, tracking=True)
    
    # Dates
    expected_review_date = fields.Date('Expected Review Date')
    completion_date = fields.Date('Completion Date')
    
    # Additional
    internal_notes = fields.Text('Internal Notes')
    doctor_advice = fields.Text('Doctor Advice')
    
    # Activity Log
    activity_ids = fields.One2many('medical.case.activity', 
                                   'case_id', 'Activity Log')
    
    # Computed Fields
    days_open = fields.Integer('Days Open', compute='_compute_days_open')
    is_overdue = fields.Boolean('Is Overdue', compute='_compute_overdue')

    @api.model
    def create(self, vals):
        if vals.get('name', 'New') == 'New':
            vals['name'] = self.env['ir.sequence'].next_by_code(
                'medical.case') or 'New'
        result = super(MedicalCase, self).create(vals)
        result._log_activity('Case Created', 
                            f'Case registered by {self.env.user.name}')
        result._send_notifications('created')
        return result

    def write(self, vals):
        result = super(MedicalCase, self).write(vals)
        if 'state' in vals:
            self._log_activity('Status Changed', 
                              f'Status updated to {dict(self._fields["state"].selection).get(vals["state"])}')
            self._send_notifications('updated')
        if 'doctor_id' in vals:
            self._send_notifications('assigned')
        return result

    def _send_notifications(self, notification_type):
        """Send WhatsApp and Email notifications"""
        for record in self:
            # WhatsApp notification to patient
            record._send_whatsapp_to_patient(notification_type)
            
            # Email notification to patient
            record._send_email_to_patient(notification_type)
            
            # Notification to doctor if assigned
            if record.doctor_id and notification_type in ['assigned', 'updated']:
                record._send_whatsapp_to_doctor(notification_type)
                record._send_email_to_doctor(notification_type)

    def action_assign_doctor(self):
        """Open wizard to assign doctor"""
        return {
            'name': 'Assign Doctor',
            'type': 'ir.actions.act_window',
            'res_model': 'medical.assign.doctor.wizard',
            'view_mode': 'form',
            'target': 'new',
            'context': {'default_case_id': self.id}
        }

    def action_generate_istirshaad(self):
        """Generate Istirshaad Araz document"""
        return self.env.ref('umoor_sehhat_medical.action_report_istirshaad').report_action(self)

    def _log_activity(self, activity_type, description):
        """Log case activity"""
        self.env['medical.case.activity'].create({
            'case_id': self.id,
            'activity_type': activity_type,
            'description': description,
            'user_id': self.env.user.id
        })
```

### 2. Medical Doctor Model (`medical.doctor`)

```python
class MedicalDoctor(models.Model):
    _name = 'medical.doctor'
    _description = 'Medical Doctor'
    _inherit = ['mail.thread', 'mail.activity.mixin']

    name = fields.Char('Doctor Name', required=True)
    user_id = fields.Many2one('res.users', 'Related User')
    specialization = fields.Char('Specialization')
    category_ids = fields.Many2many('medical.category', 
                                    string='Handled Categories')
    phone = fields.Char('Phone')
    email = fields.Char('Email')
    whatsapp = fields.Char('WhatsApp Number')
    
    active = fields.Boolean('Active', default=True)
    
    # Statistics
    total_cases = fields.Integer('Total Cases', compute='_compute_cases')
    active_cases = fields.Integer('Active Cases', compute='_compute_cases')
    completed_cases = fields.Integer('Completed Cases', 
                                     compute='_compute_cases')
    
    case_ids = fields.One2many('medical.case', 'doctor_id', 'Cases')

    def _compute_cases(self):
        for doctor in self:
            cases = self.env['medical.case'].search([
                ('doctor_id', '=', doctor.id)
            ])
            doctor.total_cases = len(cases)
            doctor.active_cases = len(cases.filtered(
                lambda c: c.state in ['assigned', 'in_progress']
            ))
            doctor.completed_cases = len(cases.filtered(
                lambda c: c.state == 'completed'
            ))
```

### 3. Medical Category Model (`medical.category`)

```python
class MedicalCategory(models.Model):
    _name = 'medical.category'
    _description = 'Medical Category'

    name = fields.Char('Category Name', required=True)
    code = fields.Char('Code')
    description = fields.Text('Description')
    active = fields.Boolean('Active', default=True)
    
    case_count = fields.Integer('Cases', compute='_compute_case_count')

    def _compute_case_count(self):
        for category in self:
            category.case_count = self.env['medical.case'].search_count([
                ('category_id', '=', category.id)
            ])
```

### 4. Case Activity Log Model (`medical.case.activity`)

```python
class MedicalCaseActivity(models.Model):
    _name = 'medical.case.activity'
    _description = 'Medical Case Activity Log'
    _order = 'create_date desc'

    case_id = fields.Many2one('medical.case', 'Case', required=True, 
                              ondelete='cascade')
    activity_type = fields.Char('Activity Type')
    description = fields.Text('Description')
    user_id = fields.Many2one('res.users', 'User', 
                              default=lambda self: self.env.user)
    create_date = fields.Datetime('Date', readonly=True)
```

---

## 🎨 Views Configuration

### 1. Kanban View (Main Dashboard)

```xml
<record id="view_medical_case_kanban" model="ir.ui.view">
    <field name="name">medical.case.kanban</field>
    <field name="model">medical.case</field>
    <field name="arch" type="xml">
        <kanban default_group_by="state" 
                class="o_kanban_small_column" 
                on_create="quick_create">
            <field name="name"/>
            <field name="patient_id"/>
            <field name="category_id"/>
            <field name="priority"/>
            <field name="doctor_id"/>
            <field name="create_date"/>
            <templates>
                <t t-name="kanban-box">
                    <div class="oe_kanban_global_click">
                        <div class="o_kanban_record_top">
                            <div class="o_kanban_record_headings">
                                <strong class="o_kanban_record_title">
                                    <field name="name"/>
                                </strong>
                            </div>
                            <div class="o_kanban_record_top_right">
                                <field name="priority" widget="priority"/>
                            </div>
                        </div>
                        <div class="o_kanban_record_body">
                            <field name="patient_id"/>
                            <br/>
                            <span class="text-muted">
                                <field name="category_id"/>
                            </span>
                            <br/>
                            <t t-if="record.doctor_id.value">
                                👨‍⚕️ <field name="doctor_id"/>
                            </t>
                        </div>
                        <div class="o_kanban_record_bottom">
                            <div class="oe_kanban_bottom_left">
                                <field name="create_date" widget="date"/>
                            </div>
                            <div class="oe_kanban_bottom_right">
                                <field name="activity_ids" widget="kanban_activity"/>
                            </div>
                        </div>
                    </div>
                </t>
            </templates>
        </kanban>
    </field>
</record>
```

### 2. Form View (Case Details)

```xml
<record id="view_medical_case_form" model="ir.ui.view">
    <field name="name">medical.case.form</field>
    <field name="model">medical.case</field>
    <field name="arch" type="xml">
        <form>
            <header>
                <button name="action_assign_doctor" 
                        string="Assign Doctor" 
                        type="object" 
                        class="oe_highlight"
                        attrs="{'invisible': [('doctor_id', '!=', False)]}"/>
                <button name="action_generate_istirshaad" 
                        string="Generate Istirshaad Araz" 
                        type="object" 
                        class="oe_highlight"/>
                <field name="state" widget="statusbar" 
                       statusbar_visible="new,assigned,in_progress,completed"/>
            </header>
            <sheet>
                <div class="oe_button_box" name="button_box">
                    <button name="toggle_active" type="object" 
                            class="oe_stat_button" icon="fa-archive">
                        <field name="active" widget="boolean_button"/>
                    </button>
                </div>
                <div class="oe_title">
                    <h1>
                        <field name="name" readonly="1"/>
                    </h1>
                </div>
                <group>
                    <group string="Patient Information">
                        <field name="patient_id" 
                               options="{'no_create': True, 'no_open': True}"/>
                        <field name="its_number"/>
                    </group>
                    <group string="Case Details">
                        <field name="category_id"/>
                        <field name="priority" widget="priority"/>
                        <field name="doctor_id"/>
                        <field name="expected_review_date"/>
                    </group>
                </group>
                <notebook>
                    <page string="Medical Information">
                        <group>
                            <field name="chief_complaint"/>
                            <field name="medical_history"/>
                            <field name="current_medications"/>
                            <field name="doctor_advice"/>
                        </group>
                    </page>
                    <page string="Activity Log">
                        <field name="activity_ids">
                            <tree>
                                <field name="create_date"/>
                                <field name="activity_type"/>
                                <field name="description"/>
                                <field name="user_id"/>
                            </tree>
                        </field>
                    </page>
                    <page string="Internal Notes">
                        <field name="internal_notes"/>
                    </page>
                </notebook>
            </sheet>
            <div class="oe_chatter">
                <field name="message_follower_ids"/>
                <field name="activity_ids"/>
                <field name="message_ids"/>
            </div>
        </form>
    </field>
</record>
```

### 3. Tree/List View

```xml
<record id="view_medical_case_tree" model="ir.ui.view">
    <field name="name">medical.case.tree</field>
    <field name="model">medical.case</field>
    <field name="arch" type="xml">
        <tree decoration-danger="priority=='urgent'" 
              decoration-info="state=='new'"
              decoration-success="state=='completed'">
            <field name="name"/>
            <field name="patient_id"/>
            <field name="category_id"/>
            <field name="priority" widget="priority"/>
            <field name="doctor_id"/>
            <field name="state" widget="badge" 
                   decoration-success="state=='completed'"
                   decoration-info="state in ('new','assigned')"
                   decoration-warning="state=='in_progress'"/>
            <field name="create_date"/>
        </tree>
    </field>
</record>
```

---

## 📱 WhatsApp Integration

### Using Twilio WhatsApp API

```python
def _send_whatsapp_to_patient(self, notification_type):
    """Send WhatsApp notification to patient"""
    if not self.patient_id.mobile:
        return
    
    # Get WhatsApp template
    template = self.env.ref(
        f'umoor_sehhat_medical.whatsapp_template_{notification_type}'
    )
    
    message = template.render_template(
        template.body_html, 
        'medical.case', 
        self.id
    )
    
    # Send via Twilio/custom WhatsApp API
    try:
        # Configure Twilio client
        account_sid = self.env['ir.config_parameter'].sudo().get_param(
            'umoor_sehhat.twilio_account_sid'
        )
        auth_token = self.env['ir.config_parameter'].sudo().get_param(
            'umoor_sehhat.twilio_auth_token'
        )
        
        from twilio.rest import Client
        client = Client(account_sid, auth_token)
        
        message = client.messages.create(
            from_='whatsapp:+14155238886',  # Twilio sandbox
            body=message,
            to=f'whatsapp:{self.patient_id.mobile}'
        )
        
        _logger.info(f'WhatsApp sent to patient: {message.sid}')
    except Exception as e:
        _logger.error(f'WhatsApp send failed: {str(e)}')
```

---

## 📄 Istirshaad Araz Report (QWeb)

```xml
<template id="report_istirshaad_araz_document">
    <t t-call="web.html_container">
        <t t-foreach="docs" t-as="doc">
            <t t-call="web.external_layout">
                <div class="page">
                    <div class="text-center">
                        <h2>Umoor Sehhat</h2>
                        <h3>Istirshaad Araz</h3>
                    </div>
                    
                    <div class="mt32">
                        <table class="table table-sm">
                            <tr>
                                <td><strong>Case ID:</strong></td>
                                <td><span t-field="doc.name"/></td>
                            </tr>
                            <tr>
                                <td><strong>Date:</strong></td>
                                <td><span t-field="doc.create_date"/></td>
                            </tr>
                            <tr>
                                <td><strong>Patient Name:</strong></td>
                                <td><span t-field="doc.patient_id.name"/></td>
                            </tr>
                            <tr>
                                <td><strong>ITS Number:</strong></td>
                                <td><span t-field="doc.its_number"/></td>
                            </tr>
                            <tr>
                                <td><strong>Category:</strong></td>
                                <td><span t-field="doc.category_id.name"/></td>
                            </tr>
                        </table>
                    </div>
                    
                    <div class="mt32">
                        <h4>Medical Details</h4>
                        <p><strong>Chief Complaint:</strong></p>
                        <p><span t-field="doc.chief_complaint"/></p>
                        
                        <p><strong>Medical History:</strong></p>
                        <p><span t-field="doc.medical_history"/></p>
                        
                        <t t-if="doc.doctor_advice">
                            <p><strong>Doctor's Advice:</strong></p>
                            <p><span t-field="doc.doctor_advice"/></p>
                        </t>
                    </div>
                    
                    <div class="mt32">
                        <p><strong>Assigned Doctor:</strong> 
                           <span t-field="doc.doctor_id.name"/></p>
                    </div>
                </div>
            </t>
        </t>
    </t>
</template>

<report id="action_report_istirshaad"
        model="medical.case"
        string="Istirshaad Araz"
        report_type="qweb-pdf"
        name="umoor_sehhat_medical.report_istirshaad_araz_document"
        file="umoor_sehhat_medical.report_istirshaad_araz"
        print_report_name="'Istirshaad - %s' % (object.name)"/>
```

---

## 🔐 Security & Access Control

### Security Groups

```xml
<!-- ir.model.access.csv -->
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_medical_case_admin,medical.case.admin,model_medical_case,group_medical_admin,1,1,1,1
access_medical_case_doctor,medical.case.doctor,model_medical_case,group_medical_doctor,1,1,0,0
access_medical_case_user,medical.case.user,model_medical_case,group_medical_user,1,0,1,0
access_medical_doctor_admin,medical.doctor.admin,model_medical_doctor,group_medical_admin,1,1,1,1
access_medical_category_all,medical.category.all,model_medical_category,base.group_user,1,0,0,0
```

### Record Rules

```xml
<!-- Doctors can only see their assigned cases -->
<record id="medical_case_doctor_rule" model="ir.rule">
    <field name="name">Doctor: See Own Cases Only</field>
    <field name="model_id" ref="model_medical_case"/>
    <field name="domain_force">[('doctor_id.user_id','=',user.id)]</field>
    <field name="groups" eval="[(4, ref('group_medical_doctor'))]"/>
</record>
```

---

## 📊 Dashboard & Analytics

### Custom Dashboard using Graph/Pivot Views

```xml
<record id="view_medical_case_graph" model="ir.ui.view">
    <field name="name">medical.case.graph</field>
    <field name="model">medical.case</field>
    <field name="arch" type="xml">
        <graph string="Case Statistics" type="bar">
            <field name="category_id"/>
            <field name="state" type="col"/>
        </graph>
    </field>
</record>

<record id="view_medical_case_pivot" model="ir.ui.view">
    <field name="name">medical.case.pivot</field>
    <field name="model">medical.case</field>
    <field name="arch" type="xml">
        <pivot string="Case Analysis">
            <field name="category_id" type="row"/>
            <field name="doctor_id" type="col"/>
            <field name="state" type="measure"/>
        </pivot>
    </field>
</record>
```

---

## 🚀 Implementation Phases

### Phase 1: Core Module (Weeks 1-3)
- ✅ Create basic module structure
- ✅ Implement models (Medical Case, Doctor, Category)
- ✅ Build Kanban, Form, Tree views
- ✅ Set up security groups and access rights
- ✅ Implement sequence for Case IDs

### Phase 2: Workflow & Notifications (Weeks 4-5)
- ✅ Implement state transitions
- ✅ Build activity logging system
- ✅ Configure email notifications
- ✅ Integrate WhatsApp API (Twilio)
- ✅ Create email/WhatsApp templates

### Phase 3: Istirshaad Generation (Week 6)
- ✅ Design Istirshaad Araz QWeb template
- ✅ Implement PDF generation
- ✅ Add document download functionality
- ✅ Test with actual data

### Phase 4: Reporting & Dashboard (Week 7)
- ✅ Create dashboard views
- ✅ Implement graph and pivot views
- ✅ Build custom reports
- ✅ Add filters and search functionality

### Phase 5: Testing & Refinement (Week 8)
- ✅ User acceptance testing
- ✅ Bug fixes and optimizations
- ✅ Performance tuning
- ✅ Documentation

### Phase 6: Deployment & Training (Weeks 9-10)
- ✅ Server setup and deployment
- ✅ Data migration (if applicable)
- ✅ User training sessions
- ✅ Go-live support

---

## 🛠️ Technical Requirements

### Server Requirements
- **OS:** Ubuntu 20.04/22.04 LTS or Debian
- **RAM:** Minimum 4GB (8GB recommended)
- **CPU:** 2+ cores
- **Storage:** 20GB+ SSD
- **Python:** 3.8+
- **PostgreSQL:** 12+
- **Odoo:** v17 Community/Enterprise

### Python Dependencies
```
twilio>=7.0.0  # WhatsApp notifications
reportlab>=3.6.0  # PDF generation
pillow>=9.0.0  # Image processing
```

### External Services
- **Twilio:** WhatsApp Business API
- **SMTP Server:** Email notifications
- **Backup:** Daily automated backups

---

## 💰 Cost Estimation

### Development Costs (Estimated)
- Module Development: 80-120 hours
- WhatsApp Integration: 15-20 hours
- Testing & QA: 20-30 hours
- Training & Documentation: 10-15 hours
- **Total:** 125-185 hours

### Infrastructure Costs (Monthly)
- Cloud Server (DigitalOcean/AWS): $20-50/month
- Twilio WhatsApp API: ~$0.005/message
- SSL Certificate: Free (Let's Encrypt)
- Backup Storage: $5-10/month

---

## 📚 Additional Features (Future Scope)

1. **Mobile App** (React Native/Flutter)
2. **Patient Portal** for self-registration
3. **Prescription Management**
4. **Lab Integration** (HL7/FHIR)
5. **Telemedicine Integration**
6. **AI-Powered Case Categorization**
7. **Analytics Dashboard** with ML insights
8. **Multi-language Support** (Arabic/English)

---

## 📞 Support & Maintenance

### Post-Go-Live Support
- 3 months warranty period
- Bug fixes and minor updates
- Monthly system health checks
- User support via email/WhatsApp

### Maintenance Plan
- Regular Odoo updates
- Security patches
- Performance optimization
- Backup verification

---

## ✅ Success Metrics

- ✅ 100% digital case tracking (eliminate manual processes)
- ✅ 50% reduction in case processing time
- ✅ 95%+ notification delivery rate
- ✅ Real-time dashboard accessibility
- ✅ Zero data loss
- ✅ User satisfaction >90%

---

## 🎓 Training Plan

### Admin Training (4 hours)
- System configuration
- User management
- Report generation
- Backup/restore procedures

### Doctor Training (2 hours)
- Login and navigation
- Case viewing and updates
- Communication with patients
- Istirshaad generation

### Data Entry Staff Training (3 hours)
- Case registration
- Data entry best practices
- Status updates
- Document handling

---

**Document Prepared By:** Centrix Plus Development Team  
**Date:** January 17, 2026  
**Version:** 1.0
