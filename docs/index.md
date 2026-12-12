
# What is Trio?

<video controls  preload="metadata">
  <source src="assets/videos/trio-intro.mp4" type="video/mp4">
  Your browser doesn’t support the HTML5 video tag.
</video>

![Trio Logo](assets/images/trio-logo.png){ .skip-lightbox width="150" align="right" }

Trio is an open-source automated insulin delivery system (OS-AID) for iOS based on the [OpenAPS algorithm](https://github.com/OpenAPS/oref0) with [adaptations for Trio](https://github.com/nightscout/trio-oref).  

This system considers your user-entered settings, carbohydrates, and historical insulin use to automate insulin delivery to reduce the time spent managing your diabetes.

## What Trio 1.1.0 Supports

- **Pumps:** Omnipod (Classic/Eros, DASH, 5), Medtronic MiniMed (selected models), Medtrum Nano, Dana (DanaRS, Dana-i), and Tandem Mobi (labeled "Beta" in the app). See [Compatible Pumps](install/build/requirements/devices/pump.md#compatible-pumps).
- **CGMs:** Dexcom G6 / ONE, Dexcom G7 / ONE+ / Stelo, FreeStyle Libre 1 / 2 / 2 Plus (limited models), FreeStyle Libre 3 / 3 Plus, Eversense E3 / 365, Accu-Chek SmartGuide, and Syai Ultra, plus xDrip4iOS and Nightscout as glucose sources. See [Compatible CGM](install/build/requirements/devices/cgm.md).
- **New in 1.1.0:**
    - [Therapy Profiles](configuration/settings/therapy/therapy-profiles.md): several sets of therapy settings that you can switch between or schedule
    - Direct connection to Dexcom G6 / ONE and G7 / ONE+ / Stelo sensors without the Dexcom app
    - Tandem Mobi (Beta), Dexcom Stelo, and Syai Ultra support
    - A new [Report a Problem](help/share-logs.md) screen for sharing logs or sending a private report to the Trio team
- **Services:** [Nightscout](configuration/settings/services/nightscout.md), [Tidepool](configuration/settings/services/tidepool.md), and [Apple Health](configuration/settings/services/apple-health.md)

Device support depends on model, region, and firmware. Always check the linked pages before you buy or switch devices.

Before starting with Trio, you should evaluate all your closed-loop options, including:

- Commercial systems
- Other open-source applications
    - [Loop](https://loopkit.github.io/loopdocs/)
    - [AndroidAPS](https://androidaps.readthedocs.io/)


!!! important "🚧 Documentation Under Construction 🚧"
    
    This documentation is being released while still under construction. Please keep in mind the following information:

    - Any page with a ✏️ indicates the information has not yet been updated. The information on those pages should not be referenced at this time.
    - We welcome assistance with proofreading, editing, and updating the information in this documentation. If you would like to contribute to the documentation, please submit issues or PRs [here](https://github.com/nightscout/trio-docs)
    - New educational videos are coming soon.


- - -
# Getting Started

!!! warning "Warning"
    Trio is a DIY, open-source community project.  
    It has not been evaluated by any regulatory agency and is not approved by any healthcare authority.  
    You build and run Trio at your own risk.

To use Trio, you are required to [build the application](install/index.md) from the source code. This does not require substantial technical know-how but is a time-consuming process. You may need several sessions to complete your first build.

Upon installation, you will follow an onboarding wizard in the app to configure your settings optimally. We strongly recommend using the [New User Setup Guide](configuration/new-user-setup.md) as you walk through onboarding so you are able to easily reference any additional information you may need.

If you find yourself stuck, the community is here to help on [Discord](https://discord.triodocs.org) or [Facebook](https://facebook.triodocs.org).

- - -
# Contribution

Trio is built by a volunteer community. If you are interested in helping as a programmer, you can contribute to the [Trio](https://github.com/nightscout/Trio) or [Trio-Oref](https://github.com/nightscout/trio-oref) code base. Trio is written in Swift. The Trio-Oref/OpenAPS algorithm was originally written in JavaScript, and the app now runs it as Swift code.

You can also provide support in online support groups by sharing your own success and troubleshooting common errors.
