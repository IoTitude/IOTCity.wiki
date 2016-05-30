# Testcase ID  : TCID0001 Verify metering unit activation

## Author Jaakko Pöyhönen

Subsystem:  
* [Instapp](subsystem-Instapp)
* [Metering unit](subsystem-metering-unit)

Requirement:  
* [YVM0002](Requirement-Specification#requirements-for-the-mobile-application)

Use case:  
* [Enable the meter after installation](Enable-the-meter-after-installation)

### Version history

  * 26.5.2016 / V 0.1


## Test description

* Verify metering unit activation.

## Test goal

* Verify that the metering unit is succesfully activated in 1 minute after enabling it with Instapp.

## Pre-state

* Metering unit is powered on.
* Metering unit led is flashing at 1 hz frequency, indicating that it is connected to network and waiting for activation.
* Instapp is running and ready to activate a metering unit.

## Test Steps

Repeat the steps X times.

| Action | Expected outcome |
| ---------- | -------------- |
| 1. Launch the QR-reader in Instapp. | The Instapp QR-reader is turned on. |
| 2. Identify the metering unit using the QR-reader. | The Instapp activation view is opened. |
| 3. Press the Activate button. | The metering unit is activated and the led stops flashing. |
| 4. Press Deactivate in the instapp activation view. | The metering unit is deactivated and the led starts flashing. |


## Take into consideration

 * The activation should not take over 1 min.
 * The deactivation should not take over 1 min.

## End-State

 * The metering unit is deactivated and the led is flashing.

## Pass/Fail Criteria

* PASS: Every activation and deactivation was succesful in < 1 minute.
* FAIL: Activation or deactivation took > 1 minute.
