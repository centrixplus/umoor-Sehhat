# Doctor Assignment Wizard - Complete Implementation Guide

## 🎯 Overview

The Doctor Assignment Wizard is a critical component that allows administrators to assign medical cases to doctors with automated notifications and activity tracking.

---

## 📁 File Structure

```
umoor_sehhat_medical/
├── wizards/
│   ├── __init__.py
│   ├── assign_doctor_wizard.py
│   └── assign_doctor_wizard_views.xml
├── data/
│   ├── whatsapp_templates.xml
│   └── email_templates.xml
```

---

## 🔧 Wizard Model Implementation

### `wizards/assign_doctor_wizard.py`

```python
from odoo import models, fields, api, _
from odoo.exceptions import UserError
import logging

_logger = logging.getLogger(__name__)

class AssignDoctorWizard(models.TransientModel):
    _name = 'medical.assign.doctor.wizard'
    _description = 'Assign Doctor to Medical Case'

    # Case Information
    case_id = fields.Many2one('medical.case', 'Medical Case', 
                              required=True, ondelete='cascade')
    case_category = fields.Char('Case Category', 
                                related='case_id.category_id.name', 
                                readonly=True)
    patient_name = fields.Char('Patient Name', 
                               related='case_id.patient_id.name', 
                               readonly=True)
    current_state = fields.Selection(related='case_id.state', 
                                     string='Current Status',
                                     readonly=True)
    
    # Doctor Selection
    doctor_id = fields.Many2one('medical.doctor', 'Select Doctor', 
                                required=True)
    
    # Doctor Information (for display)
    doctor_specialization = fields.Char('Specialization', 
                                       related='doctor_id.specialization', 
                                       readonly=True)
    doctor_active_cases = fields.Integer('Active Cases', 
                                         related='doctor_id.active_cases', 
                                         readonly=True)
    doctor_phone = fields.Char('Contact Number', 
                              related='doctor_id.phone', 
                              readonly=True)
    doctor_whatsapp = fields.Char('WhatsApp Number', 
                                  related='doctor_id.whatsapp', 
                                  readonly=True)
    doctor_email = fields.Char('Email', 
                              related='doctor_id.email', 
                              readonly=True)
    
    # Assignment Details
    expected_review_date = fields.Date('Expected Review Date',
                                      help="When should the doctor review this case?")
    assignment_notes = fields.Text('Assignment Notes',
                                  help="Special instructions for the doctor")
    
    # Notification Options
    notify_doctor_whatsapp = fields.Boolean('Notify Doctor via WhatsApp', 
                                            default=True)
    notify_doctor_email = fields.Boolean('Notify Doctor via Email', 
                                        default=True)
    notify_patient_whatsapp = fields.Boolean('Notify Patient via WhatsApp', 
                                             default=True)
    notify_patient_email = fields.Boolean('Notify Patient via Email', 
                                         default=True)
    
    # Validation flags
    is_reassignment = fields.Boolean('Is Reassignment', 
                                    compute='_compute_is_reassignment')
    previous_doctor = fields.Char('Previous Doctor', 
                                 compute='_compute_is_reassignment')

    @api.depends('case_id', 'case_id.doctor_id')
    def _compute_is_reassignment(self):
        """Check if this is a reassignment"""
        for wizard in self:
            if wizard.case_id.doctor_id:
                wizard.is_reassignment = True
                wizard.previous_doctor = wizard.case_id.doctor_id.name
            else:
                wizard.is_reassignment = False
                wizard.previous_doctor = ''

    @api.onchange('doctor_id')
    def _onchange_doctor_id(self):
        """Validate doctor selection"""
        if self.doctor_id:
            # Check if doctor handles this category
            if self.case_id.category_id not in self.doctor_id.category_ids:
                return {
                    'warning': {
                        'title': 'Category Mismatch',
                        'message': f'{self.doctor_id.name} does not typically handle {self.case_id.category_id.name} cases. Are you sure you want to assign this case?'
                    }
                }
            
            # Warn if doctor has too many active cases
            if self.doctor_id.active_cases > 15:
                return {
                    'warning': {
                        'title': 'High Case Load',
                        'message': f'{self.doctor_id.name} currently has {self.doctor_id.active_cases} active cases. Consider assigning to another doctor.'
                    }
                }

    def action_assign_doctor(self):
        """Main action to assign doctor and send notifications"""
        self.ensure_one()
        
        if not self.doctor_id:
            raise UserError(_('Please select a doctor before assigning.'))
        
        # Check if reassignment
        if self.is_reassignment:
            _logger.info(f'Reassigning case {self.case_id.name} from {self.previous_doctor} to {self.doctor_id.name}')
        
        # Update the case
        vals = {
            'doctor_id': self.doctor_id.id,
            'state': 'assigned',
        }
        
        if self.expected_review_date:
            vals['expected_review_date'] = self.expected_review_date
        
        self.case_id.write(vals)
        
        # Add assignment notes to chatter
        if self.assignment_notes:
            self.case_id.message_post(
                body=f"<strong>Assignment Notes:</strong><br/>{self.assignment_notes}",
                subject="Doctor Assignment Notes",
                message_type='comment',
            )
        
        # Log activity in case activity log
        self._log_assignment_activity()
        
        # Send notifications
        notification_results = self._send_all_notifications()
        
        # Log notification results
        self._log_notification_results(notification_results)
        
        # Return success notification
        return self._show_success_notification()

    def _log_assignment_activity(self):
        """Log the assignment in case activity log"""
        description = f'Assigned to {self.doctor_id.name} - {self.doctor_id.specialization}'
        
        if self.is_reassignment:
            description = f'Reassigned from {self.previous_doctor} to {self.doctor_id.name}'
        
        if self.expected_review_date:
            description += f'\nExpected Review: {self.expected_review_date}'
        
        self.case_id._log_activity('Doctor Assigned', description)

    def _send_all_notifications(self):
        """Send all configured notifications and return results"""
        results = {
            'doctor_whatsapp': False,
            'doctor_email': False,
            'patient_whatsapp': False,
            'patient_email': False,
        }
        
        # Notifications to Doctor
        if self.notify_doctor_whatsapp and self.doctor_id.whatsapp:
            results['doctor_whatsapp'] = self._send_whatsapp_to_doctor()
        
        if self.notify_doctor_email and self.doctor_id.email:
            results['doctor_email'] = self._send_email_to_doctor()
        
        # Notifications to Patient
        if self.notify_patient_whatsapp and self.case_id.patient_id.mobile:
            results['patient_whatsapp'] = self._send_whatsapp_to_patient()
        
        if self.notify_patient_email and self.case_id.patient_id.email:
            results['patient_email'] = self._send_email_to_patient()
        
        return results

    def _send_whatsapp_to_doctor(self):
        """Send WhatsApp notification to assigned doctor"""
        try:
            template = self.env.ref(
                'umoor_sehhat_medical.whatsapp_template_doctor_assignment'
            )
            
            # Render message
            message = template._render_template(
                template.body_html,
                'medical.assign.doctor.wizard',
                [self.id]
            )[self.id]
            
            # Send via Twilio
            self._send_twilio_whatsapp(
                to_number=self.doctor_id.whatsapp,
                message=message
            )
            
            # Log success
            self.case_id._log_activity(
                'Notification Sent',
                f'WhatsApp notification sent to {self.doctor_id.name}'
            )
            
            return True
            
        except Exception as e:
            _logger.error(f'Failed to send WhatsApp to doctor: {str(e)}')
            return False

    def _send_email_to_doctor(self):
        """Send email notification to assigned doctor"""
        try:
            template = self.env.ref(
                'umoor_sehhat_medical.email_template_doctor_assignment'
            )
            template.send_mail(self.case_id.id, force_send=True)
            
            # Log success
            self.case_id._log_activity(
                'Notification Sent',
                f'Email notification sent to {self.doctor_id.name}'
            )
            
            return True
            
        except Exception as e:
            _logger.error(f'Failed to send email to doctor: {str(e)}')
            return False

    def _send_whatsapp_to_patient(self):
        """Send WhatsApp notification to patient"""
        try:
            template = self.env.ref(
                'umoor_sehhat_medical.whatsapp_template_patient_assignment'
            )
            
            # Render message
            message = template._render_template(
                template.body_html,
                'medical.assign.doctor.wizard',
                [self.id]
            )[self.id]
            
            # Send via Twilio
            self._send_twilio_whatsapp(
                to_number=self.case_id.patient_id.mobile,
                message=message
            )
            
            # Log success
            self.case_id._log_activity(
                'Notification Sent',
                f'WhatsApp notification sent to patient {self.case_id.patient_id.name}'
            )
            
            return True
            
        except Exception as e:
            _logger.error(f'Failed to send WhatsApp to patient: {str(e)}')
            return False

    def _send_email_to_patient(self):
        """Send email notification to patient"""
        try:
            template = self.env.ref(
                'umoor_sehhat_medical.email_template_patient_assignment'
            )
            template.send_mail(self.case_id.id, force_send=True)
            
            # Log success
            self.case_id._log_activity(
                'Notification Sent',
                f'Email notification sent to patient {self.case_id.patient_id.name}'
            )
            
            return True
            
        except Exception as e:
            _logger.error(f'Failed to send email to patient: {str(e)}')
            return False

    def _send_twilio_whatsapp(self, to_number, message):
        """
        Send WhatsApp message via Twilio
        
        Args:
            to_number (str): Recipient WhatsApp number (format: +965XXXXXXXX)
            message (str): Message text to send
        """
        # Get Twilio credentials from system parameters
        account_sid = self.env['ir.config_parameter'].sudo().get_param(
            'umoor_sehhat.twilio_account_sid'
        )
        auth_token = self.env['ir.config_parameter'].sudo().get_param(
            'umoor_sehhat.twilio_auth_token'
        )
        from_number = self.env['ir.config_parameter'].sudo().get_param(
            'umoor_sehhat.twilio_whatsapp_number',
            default='whatsapp:+14155238886'  # Twilio sandbox default
        )
        
        if not account_sid or not auth_token:
            raise UserError(_('Twilio credentials not configured. Please configure in System Parameters.'))
        
        # Import Twilio client
        try:
            from twilio.rest import Client
        except ImportError:
            raise UserError(_('Twilio library not installed. Please install: pip install twilio'))
        
        # Create Twilio client
        client = Client(account_sid, auth_token)
        
        # Format phone number for WhatsApp
        if not to_number.startswith('whatsapp:'):
            to_number = f'whatsapp:{to_number}'
        
        # Send message
        sent_message = client.messages.create(
            from_=from_number,
            body=message,
            to=to_number
        )
        
        _logger.info(f'WhatsApp message sent. SID: {sent_message.sid}')
        
        return sent_message

    def _log_notification_results(self, results):
        """Log notification sending results"""
        notifications_sent = []
        notifications_failed = []
        
        if results['doctor_whatsapp']:
            notifications_sent.append('Doctor WhatsApp')
        else:
            notifications_failed.append('Doctor WhatsApp')
        
        if results['doctor_email']:
            notifications_sent.append('Doctor Email')
        else:
            notifications_failed.append('Doctor Email')
        
        if results['patient_whatsapp']:
            notifications_sent.append('Patient WhatsApp')
        else:
            notifications_failed.append('Patient WhatsApp')
        
        if results['patient_email']:
            notifications_sent.append('Patient Email')
        else:
            notifications_failed.append('Patient Email')
        
        # Log summary
        if notifications_sent:
            self.case_id.message_post(
                body=f"<strong>Notifications Sent:</strong><br/>• " + "<br/>• ".join(notifications_sent),
                subject="Notification Summary",
                message_type='notification',
            )
        
        if notifications_failed:
            _logger.warning(f'Some notifications failed for case {self.case_id.name}: {notifications_failed}')

    def _show_success_notification(self):
        """Show success notification to user"""
        message = f'Case {self.case_id.name} successfully assigned to {self.doctor_id.name}'
        
        if self.is_reassignment:
            message = f'Case {self.case_id.name} reassigned to {self.doctor_id.name}'
        
        return {
            'type': 'ir.actions.client',
            'tag': 'display_notification',
            'params': {
                'title': _('Success!'),
                'message': message,
                'type': 'success',
                'sticky': False,
                'next': {'type': 'ir.actions.act_window_close'},
            }
        }
```

---

## 🎨 Wizard View Implementation

### `wizards/assign_doctor_wizard_views.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
    
    <!-- Assign Doctor Wizard Form -->
    <record id="view_assign_doctor_wizard_form" model="ir.ui.view">
        <field name="name">medical.assign.doctor.wizard.form</field>
        <field name="model">medical.assign.doctor.wizard</field>
        <field name="arch" type="xml">
            <form string="Assign Doctor">
                
                <!-- Warning for Assignment -->
                <div class="alert alert-warning" role="alert" style="margin-bottom: 16px;">
                    <div class="d-flex align-items-start">
                        <i class="fa fa-exclamation-triangle fa-2x mr-2" style="color: #856404;"/>
                        <div>
                            <strong>Assignment Notice</strong>
                            <p class="mb-0">
                                Once assigned, the doctor will be notified via WhatsApp and Email. 
                                The case status will automatically change to "Assigned to Doctor".
                            </p>
                        </div>
                    </div>
                </div>
                
                <!-- Reassignment Warning -->
                <div class="alert alert-info" role="alert" 
                     attrs="{'invisible': [('is_reassignment', '=', False)]}"
                     style="margin-bottom: 16px;">
                    <strong>Reassignment Detected</strong>
                    <p class="mb-0">
                        This case is currently assigned to <field name="previous_doctor" readonly="1" class="font-weight-bold"/>. 
                        Proceeding will reassign the case.
                    </p>
                </div>
                
                <sheet>
                    <group>
                        <group string="Case Information">
                            <field name="case_id" invisible="1"/>
                            <field name="is_reassignment" invisible="1"/>
                            <field name="patient_name" readonly="1"/>
                            <field name="case_category" readonly="1"/>
                            <field name="current_state" widget="badge" 
                                   decoration-info="current_state == 'new'"
                                   decoration-warning="current_state == 'assigned'"
                                   decoration-primary="current_state == 'in_progress'"
                                   decoration-success="current_state == 'completed'"/>
                        </group>
                    </group>
                    
                    <group>
                        <group string="Doctor Assignment">
                            <field name="doctor_id" 
                                   options="{'no_create': True, 'no_open': True}"
                                   domain="[('active', '=', True)]"
                                   required="1"/>
                            <field name="expected_review_date"/>
                        </group>
                    </group>
                    
                    <!-- Doctor Information Card -->
                    <group attrs="{'invisible': [('doctor_id', '=', False)]}" 
                           class="oe_subtotal_footer_separator">
                        <div class="alert alert-info" role="alert" style="width: 100%;">
                            <h4>
                                <i class="fa fa-user-md"/> Doctor Information
                            </h4>
                            <group col="4">
                                <label for="doctor_specialization" string="Specialization"/>
                                <field name="doctor_specialization" readonly="1" nolabel="1"/>
                                
                                <label for="doctor_active_cases" string="Active Cases"/>
                                <field name="doctor_active_cases" readonly="1" nolabel="1"/>
                                
                                <label for="doctor_phone" string="Phone"/>
                                <field name="doctor_phone" readonly="1" nolabel="1" widget="phone"/>
                                
                                <label for="doctor_whatsapp" string="WhatsApp"/>
                                <field name="doctor_whatsapp" readonly="1" nolabel="1" widget="phone"/>
                                
                                <label for="doctor_email" string="Email"/>
                                <field name="doctor_email" readonly="1" nolabel="1" widget="email"/>
                            </group>
                        </div>
                    </group>
                    
                    <group>
                        <field name="assignment_notes" 
                               placeholder="Add any special instructions or notes for the doctor..."
                               nolabel="1"/>
                    </group>
                    
                    <group string="📧 Notification Settings">
                        <group string="Doctor Notifications">
                            <field name="notify_doctor_whatsapp"/>
                            <field name="notify_doctor_email"/>
                        </group>
                        <group string="Patient Notifications">
                            <field name="notify_patient_whatsapp"/>
                            <field name="notify_patient_email"/>
                        </group>
                    </group>
                    
                    <!-- Notification Summary -->
                    <div class="alert alert-success" role="alert">
                        <strong>
                            <i class="fa fa-check-circle"/> Notifications will be sent to:
                        </strong>
                        <ul class="mb-0">
                            <li attrs="{'invisible': [('notify_doctor_whatsapp', '=', False)]}">
                                Doctor via WhatsApp
                            </li>
                            <li attrs="{'invisible': [('notify_doctor_email', '=', False)]}">
                                Doctor via Email
                            </li>
                            <li attrs="{'invisible': [('notify_patient_whatsapp', '=', False)]}">
                                Patient via WhatsApp
                            </li>
                            <li attrs="{'invisible': [('notify_patient_email', '=', False)]}">
                                Patient via Email
                            </li>
                        </ul>
                        <p class="mt-2 mb-0">
                            <small>Case activity log will be automatically updated.</small>
                        </p>
                    </div>
                </sheet>
                
                <footer>
                    <button name="action_assign_doctor" 
                            string="✓ Assign Doctor &amp; Send Notifications" 
                            type="object" 
                            class="btn-primary"/>
                    <button string="Cancel" class="btn-secondary" special="cancel"/>
                </footer>
            </form>
        </field>
    </record>
    
    <!-- Wizard Action -->
    <record id="action_assign_doctor_wizard" model="ir.actions.act_window">
        <field name="name">Assign Doctor</field>
        <field name="res_model">medical.assign.doctor.wizard</field>
        <field name="view_mode">form</field>
        <field name="target">new</field>
        <field name="binding_model_id" ref="model_medical_case"/>
        <field name="binding_view_types">form</field>
    </record>
    
</odoo>
```

---

## 📧 Notification Templates

### WhatsApp Templates (`data/whatsapp_templates.xml`)

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
    
    <!-- WhatsApp Template: Doctor Assignment -->
    <record id="whatsapp_template_doctor_assignment" model="mail.template">
        <field name="name">WhatsApp: Doctor Assignment Notification</field>
        <field name="model_id" ref="model_medical_assign_doctor_wizard"/>
        <field name="body_html" type="html">
<![CDATA[
🏥 *Umoor Sehhat - New Case Assignment*

Assalamu Alaikum Dr. ${object.doctor_id.name},

A new medical case has been assigned to you:

📋 *Case Details:*
• Case ID: ${object.case_id.name}
• Patient: ${object.case_id.patient_id.name}
• ITS Number: ${object.case_id.its_number or 'N/A'}
• Category: ${object.case_id.category_id.name}
• Priority: ${object.case_id.priority.upper()}

📝 *Chief Complaint:*
${object.case_id.chief_complaint}

% if object.case_id.medical_history:
📖 *Medical History:*
${object.case_id.medical_history[:200]}...
% endif

% if object.expected_review_date:
📅 *Expected Review Date:* ${object.expected_review_date}
% endif

% if object.assignment_notes:
💬 *Assignment Notes:*
${object.assignment_notes}
% endif

Please log in to the Umoor Sehhat system to review the complete case details and provide your medical advice.

---
*Umoor Sehhat Medical Department*
May Allah facilitate your work
]]>
        </field>
    </record>
    
    <!-- WhatsApp Template: Patient Assignment -->
    <record id="whatsapp_template_patient_assignment" model="mail.template">
        <field name="name">WhatsApp: Patient Assignment Notification</field>
        <field name="model_id" ref="model_medical_assign_doctor_wizard"/>
        <field name="body_html" type="html">
<![CDATA[
🏥 *Umoor Sehhat - Case Update*

Assalamu Alaikum ${object.case_id.patient_id.name},

Your medical case has been assigned to a specialist doctor.

📋 *Case Details:*
• Case ID: ${object.case_id.name}
• Doctor: ${object.doctor_id.name}
• Specialization: ${object.doctor_id.specialization}
• Category: ${object.case_id.category_id.name}

% if object.expected_review_date:
📅 *Expected Review Date:* ${object.expected_review_date}
% endif

Your doctor will review your case and provide medical advice soon. You will be notified once the doctor provides their recommendations.

If you have any urgent concerns, please contact our office immediately.

---
*Umoor Sehhat Medical Department*
May Allah grant you shifa (healing)
]]>
        </field>
    </record>
    
</odoo>
```

### Email Templates (`data/email_templates.xml`)

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
    
    <!-- Email Template: Doctor Assignment -->
    <record id="email_template_doctor_assignment" model="mail.template">
        <field name="name">Email: Doctor Assignment Notification</field>
        <field name="model_id" ref="model_medical_case"/>
        <field name="email_from">${(object.company_id.email or user.email)|safe}</field>
        <field name="email_to">${object.doctor_id.email}</field>
        <field name="subject">New Medical Case Assignment - ${object.name}</field>
        <field name="body_html" type="html">
<![CDATA[
<div style="font-family: Arial, sans-serif; max-width: 600px; margin: 0 auto; background-color: #ffffff;">
    
    <!-- Header -->
    <div style="background: linear-gradient(135deg, #875a7b 0%, #714a67 100%); color: white; padding: 30px 20px; text-align: center;">
        <h1 style="margin: 0; font-size: 28px;">🏥 Umoor Sehhat</h1>
        <h2 style="margin: 10px 0 0 0; font-size: 18px; font-weight: normal;">Medical Department</h2>
    </div>
    
    <!-- Body -->
    <div style="padding: 30px 20px; background-color: #f9fafb;">
        
        <div style="background-color: white; padding: 25px; border-radius: 8px; box-shadow: 0 2px 4px rgba(0,0,0,0.1);">
            <p style="font-size: 16px; margin: 0 0 15px 0;">
                Assalamu Alaikum <strong>Dr. ${object.doctor_id.name}</strong>,
            </p>
            
            <p style="font-size: 14px; color: #4b5563; margin: 0 0 20px 0;">
                A new medical case has been assigned to you. Please review the details below:
            </p>
            
            <!-- Case Information Table -->
            <table style="width: 100%; border-collapse: collapse; margin: 20px 0;">
                <tr style="background-color: #f3f4f6;">
                    <td colspan="2" style="padding: 12px; border: 1px solid #e5e7eb;">
                        <strong style="color: #875a7b; font-size: 16px;">📋 Case Information</strong>
                    </td>
                </tr>
                <tr style="background-color: white;">
                    <td style="padding: 10px; border: 1px solid #e5e7eb; width: 40%;"><strong>Case ID:</strong></td>
                    <td style="padding: 10px; border: 1px solid #e5e7eb;">${object.name}</td>
                </tr>
                <tr style="background-color: #f9fafb;">
                    <td style="padding: 10px; border: 1px solid #e5e7eb;"><strong>Patient Name:</strong></td>
                    <td style="padding: 10px; border: 1px solid #e5e7eb;">${object.patient_id.name}</td>
                </tr>
                <tr style="background-color: white;">
                    <td style="padding: 10px; border: 1px solid #e5e7eb;"><strong>ITS Number:</strong></td>
                    <td style="padding: 10px; border: 1px solid #e5e7eb;">${object.its_number or 'N/A'}</td>
                </tr>
                <tr style="background-color: #f9fafb;">
                    <td style="padding: 10px; border: 1px solid #e5e7eb;"><strong>Category:</strong></td>
                    <td style="padding: 10px; border: 1px solid #e5e7eb;">${object.category_id.name}</td>
                </tr>
                <tr style="background-color: white;">
                    <td style="padding: 10px; border: 1px solid #e5e7eb;"><strong>Priority:</strong></td>
                    <td style="padding: 10px; border: 1px solid #e5e7eb;">
                        <span style="background-color: ${'#fee2e2' if object.priority == 'urgent' else '#dbeafe' if object.priority == 'normal' else '#d1fae5'}; 
                                     color: ${'#991b1b' if object.priority == 'urgent' else '#1e40af' if object.priority == 'normal' else '#065f46'}; 
                                     padding: 4px 12px; border-radius: 12px; font-size: 12px; font-weight: 600;">
                            ${object.priority.upper()}
                        </span>
                    </td>
                </tr>
                % if object.expected_review_date:
                <tr style="background-color: #f9fafb;">
                    <td style="padding: 10px; border: 1px solid #e5e7eb;"><strong>Expected Review:</strong></td>
                    <td style="padding: 10px; border: 1px solid #e5e7eb;">${object.expected_review_date}</td>
                </tr>
                % endif
            </table>
            
            <!-- Chief Complaint -->
            <div style="background-color: #fef3c7; padding: 15px; border-left: 4px solid #f59e0b; margin: 20px 0; border-radius: 4px;">
                <strong style="color: #92400e;">📝 Chief Complaint:</strong>
                <p style="margin: 8px 0 0 0; color: #78350f;">${object.chief_complaint}</p>
            </div>
            
            % if object.medical_history:
            <!-- Medical History -->
            <div style="background-color: #e0e7ff; padding: 15px; border-left: 4px solid #6366f1; margin: 20px 0; border-radius: 4px;">
                <strong style="color: #3730a3;">📖 Medical History:</strong>
                <p style="margin: 8px 0 0 0; color: #4338ca;">${object.medical_history}</p>
            </div>
            % endif
            
            <!-- CTA Button -->
            <div style="text-align: center; margin: 30px 0 20px 0;">
                <a href="${object.get_portal_url()}" 
                   style="display: inline-block; background-color: #875a7b; color: white; padding: 14px 32px; 
                          text-decoration: none; border-radius: 6px; font-weight: 600; font-size: 15px;
                          box-shadow: 0 4px 6px rgba(0,0,0,0.1);">
                    📋 View Full Case Details
                </a>
            </div>
            
            <p style="font-size: 13px; color: #6b7280; margin: 20px 0 0 0; text-align: center;">
                Please log in to the Umoor Sehhat system to provide your medical consultation.
            </p>
        </div>
        
    </div>
    
    <!-- Footer -->
    <div style="background-color: #1f2937; color: #d1d5db; padding: 20px; text-align: center;">
        <p style="margin: 0; font-size: 14px;">
            <strong>Umoor Sehhat Medical Department</strong>
        </p>
        <p style="margin: 8px 0 0 0; font-size: 12px; color: #9ca3af;">
            This is an automated notification. Please do not reply to this email.<br/>
            For assistance, contact our support team.
        </p>
    </div>
    
</div>
]]>
        </field>
    </record>
    
    <!-- Email Template: Patient Assignment -->
    <record id="email_template_patient_assignment" model="mail.template">
        <field name="name">Email: Patient Assignment Notification</field>
        <field name="model_id" ref="model_medical_case"/>
        <field name="email_from">${(object.company_id.email or user.email)|safe}</field>
        <field name="email_to">${object.patient_id.email}</field>
        <field name="subject">Your Medical Case Update - ${object.name}</field>
        <field name="body_html" type="html">
<![CDATA[
<div style="font-family: Arial, sans-serif; max-width: 600px; margin: 0 auto; background-color: #ffffff;">
    
    <!-- Header -->
    <div style="background: linear-gradient(135deg, #875a7b 0%, #714a67 100%); color: white; padding: 30px 20px; text-align: center;">
        <h1 style="margin: 0; font-size: 28px;">🏥 Umoor Sehhat</h1>
        <h2 style="margin: 10px 0 0 0; font-size: 18px; font-weight: normal;">Case Update Notification</h2>
    </div>
    
    <!-- Body -->
    <div style="padding: 30px 20px; background-color: #f9fafb;">
        
        <div style="background-color: white; padding: 25px; border-radius: 8px; box-shadow: 0 2px 4px rgba(0,0,0,0.1);">
            <p style="font-size: 16px; margin: 0 0 15px 0;">
                Assalamu Alaikum <strong>${object.patient_id.name}</strong>,
            </p>
            
            <p style="font-size: 14px; color: #4b5563; margin: 0 0 20px 0;">
                We are pleased to inform you that your medical case has been assigned to one of our specialist doctors.
            </p>
            
            <!-- Case & Doctor Info -->
            <table style="width: 100%; border-collapse: collapse; margin: 20px 0;">
                <tr style="background-color: #d1fae5;">
                    <td colspan="2" style="padding: 12px; border: 1px solid #86efac;">
                        <strong style="color: #065f46; font-size: 16px;">✅ Assignment Confirmed</strong>
                    </td>
                </tr>
                <tr style="background-color: white;">
                    <td style="padding: 10px; border: 1px solid #e5e7eb; width: 40%;"><strong>Your Case ID:</strong></td>
                    <td style="padding: 10px; border: 1px solid #e5e7eb;">${object.name}</td>
                </tr>
                <tr style="background-color: #f9fafb;">
                    <td style="padding: 10px; border: 1px solid #e5e7eb;"><strong>Assigned Doctor:</strong></td>
                    <td style="padding: 10px; border: 1px solid #e5e7eb;">${object.doctor_id.name}</td>
                </tr>
                <tr style="background-color: white;">
                    <td style="padding: 10px; border: 1px solid #e5e7eb;"><strong>Specialization:</strong></td>
                    <td style="padding: 10px; border: 1px solid #e5e7eb;">${object.doctor_id.specialization}</td>
                </tr>
                <tr style="background-color: #f9fafb;">
                    <td style="padding: 10px; border: 1px solid #e5e7eb;"><strong>Category:</strong></td>
                    <td style="padding: 10px; border: 1px solid #e5e7eb;">${object.category_id.name}</td>
                </tr>
                % if object.expected_review_date:
                <tr style="background-color: white;">
                    <td style="padding: 10px; border: 1px solid #e5e7eb;"><strong>Expected Review:</strong></td>
                    <td style="padding: 10px; border: 1px solid #e5e7eb;">${object.expected_review_date}</td>
                </tr>
                % endif
            </table>
            
            <!-- Next Steps -->
            <div style="background-color: #f0f9ff; padding: 15px; border-left: 4px solid #0ea5e9; margin: 20px 0; border-radius: 4px;">
                <strong style="color: #075985;">📌 Next Steps:</strong>
                <ul style="margin: 10px 0 0 0; padding-left: 20px; color: #0c4a6e;">
                    <li>Your doctor will review your case details</li>
                    <li>You will receive medical advice and recommendations</li>
                    <li>We will notify you of any updates via WhatsApp and Email</li>
                </ul>
            </div>
            
            <p style="font-size: 13px; color: #6b7280; margin: 20px 0 0 0; text-align: center;">
                If you have any urgent concerns, please contact our office immediately.
            </p>
        </div>
        
    </div>
    
    <!-- Footer -->
    <div style="background-color: #1f2937; color: #d1d5db; padding: 20px; text-align: center;">
        <p style="margin: 0; font-size: 14px;">
            <strong>Umoor Sehhat Medical Department</strong>
        </p>
        <p style="margin: 8px 0 0 0; font-size: 12px; color: #9ca3af;">
            May Allah grant you shifa (healing)<br/>
            This is an automated notification. For assistance, contact our support team.
        </p>
    </div>
    
</div>
]]>
        </field>
    </record>
    
</odoo>
```

---

## ⚙️ Configuration Guide

### 1. Install Twilio Python Library

```bash
pip install twilio --break-system-packages
```

### 2. Configure System Parameters

Navigate to: **Settings → Technical → Parameters → System Parameters**

Add the following parameters:

| Key | Value | Description |
|-----|-------|-------------|
| `umoor_sehhat.twilio_account_sid` | Your Twilio Account SID | From Twilio Console |
| `umoor_sehhat.twilio_auth_token` | Your Twilio Auth Token | From Twilio Console |
| `umoor_sehhat.twilio_whatsapp_number` | `whatsapp:+14155238886` | Twilio WhatsApp Sandbox Number |

### 3. Test WhatsApp Integration

1. Join Twilio WhatsApp Sandbox:
   - Send "join <your-sandbox-name>" to +1 415 523 8886
   
2. Test sending a message from Odoo

3. For production, apply for WhatsApp Business API approval

---

## 🧪 Testing Checklist

- [ ] Wizard opens correctly from case form view
- [ ] Doctor selection dropdown filters by category
- [ ] Doctor information card displays correctly
- [ ] Validation works for empty doctor selection
- [ ] WhatsApp notification sent to doctor
- [ ] Email notification sent to doctor
- [ ] WhatsApp notification sent to patient
- [ ] Email notification sent to patient
- [ ] Case status updates to "Assigned"
- [ ] Activity log records assignment
- [ ] Chatter shows assignment notes
- [ ] Reassignment scenario works correctly
- [ ] Success notification displays

---

## 📊 Usage Flow

1. **Open Case** → Click "Assign Doctor" button
2. **Wizard Opens** → Shows case information
3. **Select Doctor** → Choose from filtered list
4. **Doctor Info Loads** → View doctor details
5. **Set Review Date** → Optional expected review date
6. **Add Notes** → Optional assignment instructions
7. **Configure Notifications** → Choose which to send
8. **Assign** → Click "Assign Doctor & Send Notifications"
9. **Notifications Sent** → WhatsApp & Email dispatched
10. **Activity Logged** → Full audit trail created
11. **Success** → Confirmation message shown

---

**End of Doctor Assignment Wizard Implementation Guide**
