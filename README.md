# IMPRIA Base: Free CRM for print shops and businesses that work with customer files

IMPRIA Base keeps customers, conversations, orders and working folders connected in one CRM on your local network. Install it on one Mac or Ubuntu computer, then work on that computer or from Windows PCs and other Macs on the same network.

The CRM and Work Center interfaces are available in English, Spanish and Russian.

Base is free to use in your own business. There is no expiry date, software subscription or license-imposed limit on the number of orders.

[Download Base](https://github.com/impria-crm/impria-base/releases/latest) | [Website](https://impria.app/?from=github) ([ES](https://impria.app/es?from=github) · [RU](https://impria.app/ru?from=github)) | [How local folders work](https://impria.app/local-folders?from=github) | [Watch the overview](https://youtu.be/Yxdjips93Ec) | [Report an issue](https://github.com/impria-crm/impria-base/issues)

IMPRIA Base is distributed here as ready-to-install macOS and Ubuntu packages. This repository contains downloads, documentation and the license; the application's source code is not published. Closed Pro components are not distributed here.

## Download and install

The current stable release is **0.6.2** for Ubuntu x86-64. Apple Silicon and Intel Macs stay on **0.6.0**; both are included in the latest release.
Both Mac installers are signed with Developer ID and notarized by Apple.
[Release notes, installers and checksums](https://github.com/impria-crm/impria-base/releases/tag/v0.6.2)

Open [Releases](https://github.com/impria-crm/impria-base/releases/latest) and choose your installation package:

| Your computer | Installer filename |
| --- | --- |
| Apple Silicon (M-series chip) | `IMPRIA-Base-<version>-macOS-arm64.dmg` |
| Intel processor | `IMPRIA-Base-<version>-macOS-x86_64.dmg` |
| Ubuntu x86-64 | `IMPRIA-Base-<version>-Ubuntu-amd64.deb` |

Choose Apple menu > About This Mac to check your processor. Open the matching DMG, launch Install IMPRIA and follow the setup instructions. On Ubuntu, open the DEB in App Center, install IMPRIA and follow First Run. The same installers are available at [impria.app](https://impria.app/?from=github).

The release includes SHA-256 checksums for all installers. GitHub's automatically generated "Source code" ZIP and TAR.GZ files contain the documentation and license for this repository.

These are installation packages, not an automatic updater for an existing Base installation. Keep your current installation and Workspace intact; contact hello@impria.app if you need help moving from an older Base version.

## Built for a print shop

I'm Sergei Oseledchik. I ran a small print shop for many years and built IMPRIA around the workflow I knew.

A customer writes on WhatsApp or by email and sends a document or artwork. You need to confirm the specifications, agree on the price, prepare the files and complete the job. When that customer returns, you need to find the previous work and understand exactly what you did for them.

In a typical setup, conversations live in a messenger or mailbox, order details live in the CRM, and working files live in folders on your computers. Keeping those parts connected takes manual work.

In Base, each customer has a CRM record and a folder. Each order has its own card and a linked folder with the same number. The conversation, specifications, status and working files belong to the same order.

This approach can also help other small businesses whose work involves documents, images, drawings, models, audio or video. Base is primarily intended for independent professionals and small teams working in one office or workshop, typically up to about 15 people.

## What you can do with Base

- Keep customer records and their order history.
- Work with conversations from connected channels alongside order information.
- Create orders manually and move them through your workflow.
- Add order line items with specifications, comments and manually entered prices.
- Use automatically created customer and order folders linked to the CRM.
- Link working files and folders to orders.
- Open an order's folder in Finder or Windows File Explorer from its CRM card.
- Send selected files to a customer through a connected channel and continue the conversation in the CRM.

In Base, a person handles customer conversations. AI employees and automated workflows are part of the paid Pro version.

## Keep working files on your network

Large-format banner artwork, a layered PSD, a Blender project or source video footage can take up a lot of space. For day-to-day work, it is often more practical to open these files from a local drive or your office network.

Base does not require you to upload working files to a cloud CRM just to associate them with an order. Save them in the linked folder and open them in your usual software.

For example, your team can keep the large source file locally while sending the customer an exported preview for approval. The working file and the file used for discussion can be different, while both belong to the same order.

Open each format in the appropriate software: PDFs in a viewer or editor, PSDs in an image editor, DWG files in CAD software and BLEND files in Blender. Base organizes the work around those files; it does not replace these applications. Sending a particular file is subject to the limits of the connected channel.

## Businesses that may find Base useful

The shared workflow is straightforward: discuss a job with a customer, work with its files and keep a history of the work. The examples below describe ways to use the CRM, not separate industry-specific modules.

### Printing, signage and custom products

| Business | Materials associated with an order | How to use Base |
| --- | --- | --- |
| Print shops, digital printers and copy shops | Documents, artwork, images and print specifications | Keep a customer's request connected to the files, price and job status. |
| DTF, DTG, screen printing and custom apparel shops | Artwork, placement options, sizes and quantities | Discuss T-shirt or clothing orders, keep the approved design and find materials for repeat orders. |
| Personalized gifts, promotional products and sublimation | Images for mugs, caps, gifts and other products | Keep customer materials and each order's specifications alongside the conversation. |
| Sign shops, signmaking and advertising production | Sign designs, dimensions, photographs and working artwork | Agree on specifications in the conversation and share working files within the team. |
| Large-format printing, photo printing and wall murals | Large PDFs, TIFFs, PSDs and prepared images | Keep large source files locally and send selected previews for discussion. |
| Stickers, decals, vehicle graphics, vehicle wraps and airbrushing | Object photographs, references and design options | Keep the design discussion, chosen version and related working files together. |
| Label printing and packaging design | Dielines, artwork and PDFs for approval | Find materials from an earlier order and discuss changes for the next run. |
| 3D printing services, laser cutting and engraving | Models, drawings, images and production specifications | Organize inquiries, files and manually managed orders through the stages of work. |

### Design and media production

| Business | Materials associated with an order | How to use Base |
| --- | --- | --- |
| Graphic design studios and prepress specialists | Briefs, source files, exported artwork and feedback | Work in your usual editor, send design options and keep the customer's responses. |
| Newspaper and magazine advertising teams, publishers and digital agencies | InDesign layouts, page proofs, advertisements and web banners | Show the customer how an ad looks on a publication page or in a website mockup, discuss revisions and keep the approved version. |
| Architecture, interior design and landscape design studios | Drawings, plans, visualizations and PDFs | Keep the working project connected to the versions sent out and the customer's replies. |
| Animation studios, motion design and 3D visualization | Scripts, project files, renders and video previews | Keep project materials locally and discuss successive iterations with the customer. |
| Photography studios, video production and audio recording | Source photos, video, audio and prepared deliverables | Manage orders, find customer materials and send selected results. |
| Tattoo artists, illustrators and commissioned artists | References, sketches and photographs of the finished work | Discuss design options, keep the chosen sketch and revisit the customer's history. |

## Example: a large banner order

A customer contacts you through connected WhatsApp or email. Open their customer record and create a banner order.

1. Enter the dimensions, material, quantity, comments and price.
2. Open the linked order folder and save the working materials there.
3. Prepare the artwork in your usual software.
4. Export a small preview and link it to the order.
5. Send the preview from the CRM conversation and receive the reply there.
6. Once the customer agrees, move the order to its next stage.

The large source file stays in the local working folder. Your team opens it over the network, while the conversation records what was agreed with the customer.

## Example: an architect discussing drawing revisions

You are working on a drawing in AutoCAD or another CAD application. The working project is in the order folder.

1. Export a PDF for the customer and save it alongside the project.
2. Link the PDF to the order and send it through a connected channel.
3. Receive feedback in the conversation and add an order comment where useful.
4. Open the working folder from the CRM card and continue editing in your own application.
5. Save the next version under a separate name and send it for discussion.

For example, you might use `plan-v01.pdf` and `plan-v02.pdf`. This is your own file organization: Base does not replace version control or a specialist CAD viewer.

## Example: approving an ad for a magazine or website

An advertising manager is discussing a newspaper or magazine ad with a customer. The designer lays out the page in InDesign, saves the working project in the order folder and exports a PDF. The customer receives the PDF through the CRM conversation and sees how their ad looks on the page alongside the other content.

Feedback and subsequent versions stay in that order's conversation. Use the same process for a web banner: send the banner itself or a prepared image showing its placement on a website page. Source files stay in the working folder, while the order keeps the versions sent out and the customer's approval reply together.

## Example: an animation studio sharing a new iteration

The Blender, After Effects or editing project stays in the order folder. Export a video preview for discussion.

1. Save the preview of the new iteration and link it to the order.
2. Send the selected file to the customer from the CRM.
3. Receive the reply in the same conversation and record the requested changes in comments.
4. Continue working on the source files in your usual application.

The CRM keeps the discussion in context, while the team accesses working materials over the local network. This workflow does not include frame-by-frame annotations or a dedicated review player.

## When a customer returns six months later

A customer wants another print run, a similar item or more work on an existing project. Find their record in the CRM and open the previous orders, conversations and linked folders.

The new order gets its own card and folder inside that customer's folder. Earlier materials remain available: you can check what you discussed, which specifications you used and which files you prepared.

This history is useful both for repeat business and when another team member takes over a job.

## Full working access from Windows and Mac

One Mac or Ubuntu computer hosts the shared CRM. From a Windows PC or another Mac on the same local network, you can create and edit orders, work with customers and conversations, change statuses and open linked working folders.

Use a browser to access the CRM. To open local folders from a card, set up IMPRIA Workspace Opener and access to the shared folder on that workstation. The workstation installer and instructions are available in Work Center's files and workstations setup.

For example, a receptionist can take an order on Windows, a designer can work on its files on a Mac, and a production colleague can mark it as ready from another computer. You do not need a Mac for every employee.

Base uses the owner's account. Separate staff accounts with individual permissions are available in Pro. The reference to teams of about 15 people describes the intended audience, not a technical limit or the number of included accounts.

## Your CRM server

You can use a suitable Mac mini, including a used one, or a compatible Ubuntu x86-64 computer. Check the current installer's requirements before buying hardware.

Leave the server running in your office. The operating system offers power and login settings to help resume work after a restart.

During installation, IMPRIA configures startup after login. Follow the power and restart instructions for your operating system in Work Center.

With power and login settings configured, you can arrange for work to resume automatically after a power outage. If your security settings require a password after restarting, log in to the server first.

You do not need to rent a cloud server to run the core CRM.

## Work without internet access

After initial installation and setup, you can use the local CRM without internet access: create and edit orders, change statuses and open working files.

If a customer brings a document on a USB drive, add it to an order and carry on working. Team computers still need a working local network, and the computer running IMPRIA must be switched on.

While the internet is unavailable, external channels such as WhatsApp and email are unavailable too. When connectivity returns, IMPRIA reconnects to the channels and loads the messages retained during the interruption into the CRM.

Customer messaging, cloud synchronization of backups and downloading updates require internet access.

## Backups

Base includes optional backups. Open Backup in Work Center and CRM to configure the cloud connection and schedule.

On macOS, select a folder synchronized with your cloud storage. On Ubuntu, connect Google Drive from the server in CRM. The working database remains local; the cloud stores an additional copy.

You can use the latest successful backup when restoring on a compatible server. Keep backups separate from the working drive, and periodically check that they are being created and can be restored. Keep connection passwords and license keys separately: a working-data backup is not a substitute for them.

## Get started on one computer

1. Open the [latest Base release](https://github.com/impria-crm/impria-base/releases/latest), or choose Base at [impria.app](https://impria.app/?from=github).
2. Choose the Intel, Apple Silicon or Ubuntu x86-64 installer and check that release's system requirements.
3. Install the application and open Work Center, IMPRIA's setup interface.
4. Complete initial setup: language, the owner's personal recovery email, regional settings, the Workspace folder and CRM access.
5. Open the CRM from Work Center and create your first manual order.
6. Open that order's folder, add a test file and try your usual workflow.
7. Connect the customer channels you need. WhatsApp uses QR device pairing; email requires incoming and outgoing connection settings.
8. Check an incoming message from another account and confirm that a manual reply from the CRM arrives.

You can start working with manual orders before connecting every channel. Treat your personal recovery email and customer-facing business mailbox as separate purposes, even if the same person manages both.

## Connect other computers

1. Make sure the computer running IMPRIA and your workstations are on the same local network.
2. Open files and workstations setup in Work Center.
3. Follow the instructions for Windows or macOS. Set up access to the shared working folder and install Workspace Opener.
4. Open the shared CRM in the workstation's browser using the server's local address.
5. Check that you can create or edit a test order and open its folder from the card.

Each computer does not get a separate database: everyone works with the same CRM and shared working folders. Windows and macOS instructions differ; use the kit supplied by your installation.

## Videos and setup help

The [IMPRIA overview video](https://youtu.be/Yxdjips93Ec) explains the overall idea and the differences between Base and Pro. AI employee and automatic printing demonstrations in the overview refer to Pro.

- [IMPRIA Base setup guide](https://youtu.be/iR4l0qCELFc)
- [IMPRIA Pro setup guide](https://youtu.be/5bgV42bekfk)

Work Center includes Base help covering CRM access, email, WhatsApp, workstations and opening folders. Use it yourself or give it to your own external AI assistant as context for helping you set up the application.

Enter passwords, tokens, login codes and pairing QR codes only in the appropriate protected forms. Do not send them to an AI assistant or publish them in support requests.

## Frequently asked questions

### Is Base really free for business use?

Yes. You can use Base in your own business for free, with no expiry date or license-imposed order limit. You do not need to buy Pro or make a donation to keep using Base. Hardware and third-party provider services are not included with the free application.

### Does every employee need a Mac?

No. One compatible Mac or Ubuntu computer runs the main system. Staff can use the shared CRM and files from Windows PCs and other Macs on the same network.

### Can I install the main system on Windows?

The main IMPRIA installation is available for macOS and Ubuntu x86-64. Windows is supported as a workstation for accessing the CRM and shared files over the local network.

### Do I have to upload source files to the cloud?

Not to associate working files with orders or work together over your local network. If you send a file to a customer through an external channel or enable cloud synchronization of backups, the relevant data passes through your chosen service.

### Can I work with Photoshop, Illustrator, AutoCAD and Blender?

Keep working files in order folders and open them in the applications installed on your computers. To send something to a customer, choose a suitable source file or exported preview within the channel's capabilities. The CRM does not provide built-in editing for all these formats.

### Is there automatic version history or a separate customer approval portal?

The examples above use conversations for approval and separate filenames for different versions. They do not imply a separate customer portal, automatic version control or a specialist review tool.

### Does free Base include AI employees?

Base is for manual work with customers, orders and files. AI employees and the personal AI assistant are part of Pro. Your own external AI assistant can help you understand Base's documentation and setup.

## What Pro adds

IMPRIA Pro adds AI employees for customer conversations, a personal AI assistant, automatic job pricing based on your price list, separate staff accounts with access permissions and automated print workflows.

Start with Base and try your normal working process. Upgrade to Pro from Work Center in the installed application.

The Pro license is perpetual. New releases and additional services have separate terms; the end of a paid update-coverage period does not disable the Pro version you already own. Current prices and terms are available at [impria.app](https://impria.app/?from=github).

## License and distribution

[PolyForm Perimeter 1.0.1](https://polyformproject.org/licenses/perimeter/1.0.1) is the selected license for IMPRIA Base's own code.

The license permits free use in your own business and modifications of the provided code for your own needs. You may not use code covered by this license to provide others with a competing product or service, including free offerings. Read the full terms in [LICENSE](https://github.com/impria-crm/impria-base/blob/main/LICENSE).

Source code is not published in this repository. Any code supplied separately remains subject to its applicable license. Third-party components retain their own licenses and copyright notices. Closed Pro components are not part of Base's public scope.

## Bugs and suggestions

[Open an issue](https://github.com/impria-crm/impria-base/issues) to report a bug or suggest an improvement.

For bugs, include the Base version, computer architecture, operating system version, steps to reproduce and expected result. Add a screenshot without confidential information if useful.

If you want to share how Base fits your industry, describe your usual workflow, what worked and what is missing. These examples help improve the application and its documentation.

Do not publish customer documents, personal data, passwords, tokens or license keys.

## Support IMPRIA's development

IMPRIA is built by an independent developer. If Base helps you at work, you can star the repository, tell colleagues about it or [support development with a donation](https://web.tribute.tg/d/T7b).

Support is voluntary. You can also buy Pro if you need its features.

Sergei Oseledchik, creator of IMPRIA. Contact: [oseledchikse@gmail.com](mailto:oseledchikse@gmail.com).

[My LinkedIn](https://www.linkedin.com/in/oseledchiks/) | [IMPRIA on YouTube](https://www.youtube.com/@IMPRIA-CRM) | [IMPRIA website](https://impria.app/?from=github)

