# Panasonic-KX-FLB883-print-application

Panasonic Print is a small desktop app for printing PDF and JPG/JPEG files on the Panasonic KX‑FLB883RU. Select a file and click **Print** to send it to the printer.

![Panasonic Print demo showing how to select a PDF and send it to the printer](panasonic-print-demo-en.gif)

## Download and launch

| Platform | File | How to launch |
| --- | --- | --- |
| macOS 13 Ventura or later, Intel and Apple Silicon | `PanasonicPrint-v2.1.app.zip` | Connect the printer over USB, extract the archive, and open `PanasonicPrint.app`. |
| Windows 10/11 x64 | `PanasonicPrint-v2.1.exe` | Open the EXE. Printing requires a working printer queue in Windows. |

## Print a document

1. Click **Choose PDF…** or **Choose JPG…**.
2. Select your file and check its name in the app window.
3. Click **Print**. On Windows, select your printer if the system print dialog opens.
4. Wait for the confirmation that the job was sent. Check the printed page to confirm that printing finished.

<img width="760" height="450" alt="panasonic-print-demo-en" src="https://github.com/user-attachments/assets/36c4f2e8-3166-4e96-8dc1-4d6c2ecd5c9b" />

The demo illustrates the workflow in English. The current app builds display their controls in Russian.

## How printing works

- **macOS.** The app converts documents to monochrome A4 raster data and sends it over USB. A test PDF was printed on a KX‑FLB883RU from an Apple Silicon Mac. The build includes Intel support, but launch on an Intel Mac running macOS 13 has yet to be verified.
- **Windows.** The app sends jobs through an installed Windows print queue. Launch and physical printing with this build have yet to be verified. If the queue is unavailable, try printing a Windows test page from the printer properties. [Panasonic driver package for the KX‑FLB883RU on Windows 10](https://docs.connect.panasonic.com/pcc/support/fax/europe/table/mb763ru.htm).
