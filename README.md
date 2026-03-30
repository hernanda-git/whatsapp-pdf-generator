# WhatsApp PDF Generator

Automatically generate PDF documents from WhatsApp messages and send them back as attachments.

## How It Works

1. **Receive WhatsApp message** containing "generate" keyword
2. **OpenClaw agent reasons** about the message and extracts data
3. **Generate PDF** with business info (nama, alamat, usaha, etc.)
4. **Send PDF back** to WhatsApp as attachment

## Setup

```bash
cd ~/openclaw/skills/whatsapp-pdf-generator
npm install
```

## Usage

### For OpenClaw Agent

When you receive a WhatsApp message with "generate":

```javascript
// 1. Extract data from message using LLM reasoning
const data = {
  name: extractedName || "Test User",
  nama_usaha: extractedBusiness || "Sample Business",
  alamat: extractedAddress || "Jakarta",
  informasi_tambahan: extractedInfo || ""
};

// 2. Generate PDF
const result = await exec({
  command: `node ~/openclaw/skills/whatsapp-pdf-generator/scripts/generate-pdf.js \
    --name "${data.name}" \
    --nama-usaha "${data.nama_usaha}" \
    --alamat "${data.alamat}" \
    --info "${data.informasi_tambahan}" \
    --output /tmp/document-${Date.now()}.pdf`
});

// Parse result
const output = JSON.parse(result.stdout);
const pdfPath = output.path;

// 3. Reply with PDF attachment (OpenClaw handles WhatsApp delivery)
reply("Here's your document! 📄", { 
  attachments: [pdfPath]
});
```

### Manual Testing

```bash
# Generate test PDF
node scripts/generate-pdf.js \
  --name "Budi Santoso" \
  --nama-usaha "Toko Sumber Rejeki" \
  --alamat "Jl. Merdeka 45 Jakarta" \
  --output test.pdf

# Or with JSON input
node scripts/generate-pdf.js \
  --json '{"name":"Test","nama_usaha":"Business"}' \
  --output test.pdf
```

## Example Conversation

**User (via WhatsApp):**
> generate dokumen untuk Warung Pak Budi, alamat Jl. Sudirman 123

**Agent:**
- Detects "generate" ✓
- Extracts: `nama_usaha = "Warung Pak Budi"`, `alamat = "Jl. Sudirman 123"`
- Generates PDF
- Sends back with caption "Here's your document! 📄"

## Files

- `SKILL.md` - OpenClaw skill instructions
- `scripts/generate-pdf.js` - PDF generator
- `examples/test-data.json` - Sample data
- `package.json` - Dependencies
- `README.md` - This file

## Publishing to GitHub

Ready to publish! Create a repo and push:

```bash
cd ~/openclaw/skills/whatsapp-pdf-generator
git init
git add .
git commit -m "Initial commit: WhatsApp PDF Generator skill"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/whatsapp-pdf-generator.git
git push -u origin main
```

---

Built for **OpenClaw** 🤖
