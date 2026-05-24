<template>
  <div class="page">
    <h1>Генератор официального письма</h1>

    <form class="form" @submit.prevent="generateDocx">
      <label class="field">
        <span>Логотип</span>
        <input type="file" accept="image/*" @change="onLogoChange" />
        <img v-if="logoPreview" :src="logoPreview" alt="Превью логотипа" class="logo-preview" />
      </label>

      <label class="field">
        <span>ФИО отправителя</span>
        <input v-model="form.fio" type="text" placeholder="Например, Иванов Иван Иванович" required />
      </label>

      <label class="field">
        <span>Название компании</span>
        <input
          v-model="form.companyName"
          type="text"
          placeholder="Например, Акционерное общество «XXXXXXXXX»"
          required
        />
      </label>

      <label class="field">
        <span>Телефон</span>
        <input v-model="form.phone" type="text" placeholder="Например, +7 (495) 123-44-55" required />
      </label>

      <label class="field">
        <span>Email</span>
        <input v-model="form.email" type="email" placeholder="Например, info@example.ru" required />
      </label>

      <label class="field">
        <span>Кому отправляется</span>
        <textarea
          v-model="form.recipient"
          rows="3"
          placeholder="Старосте&#10;ООО &quot;Станкин&quot;&#10;Например, Васильеву Василию Васильевичу"
          required
        />
      </label>

      <label class="field">
        <span>Тема письма</span>
        <input v-model="form.subject" type="text" placeholder="Например, «Организационные вопросы»" required />
      </label>

      <label class="field">
        <span>Содержание письма</span>
        <textarea
          v-model="form.content"
          rows="4"
          placeholder="Например, «Хочу сдать лабораторные на пятёрку»"
          required
        />
      </label>

      <label class="field">
        <span>Кто отправитель (должность)</span>
        <input v-model="form.senderRole" type="text" placeholder="Например, Студент" required />
      </label>

      <button type="submit" class="btn" :disabled="generating">
        {{ generating ? 'Генерация…' : 'Сгенерировать DOCX' }}
      </button>
    </form>
  </div>
</template>

<script>
import {
  AlignmentType,
  BorderStyle,
  Document,
  ExternalHyperlink,
  ImageRun,
  Packer,
  Paragraph,
  Table,
  TableCell,
  TableRow,
  TextRun,
  WidthType,
} from 'docx'
import { saveAs } from 'file-saver'


export default {
  data() {
    return {
      generating: false,
      logoFile: null,
      logoPreview: null,
      form: {
        fio: '',
        companyName: '',
        phone: '',
        email: '',
        recipient: '',
        subject: '',
        content: '',
        senderRole: '',
      },
    }
  },
  methods: {
    onLogoChange(event) {
      const file = event.target.files?.[0]
      if (this.logoPreview) {
        URL.revokeObjectURL(this.logoPreview)
      }
      this.logoFile = file || null
      this.logoPreview = file ? URL.createObjectURL(file) : null
    },

    formatDate(date) {
      const day = String(date.getDate()).padStart(2, '0')
      const month = String(date.getMonth() + 1).padStart(2, '0')
      const year = date.getFullYear()
      return `${day}.${month}.${year}`
    },

    getRecipientLines() {
      return this.form.recipient
        .split('\n')
        .map((line) => line.trim())
        .filter(Boolean)
    },

    getSalutationName() {
      const lines = this.getRecipientLines()
      return lines.length ? lines[lines.length - 1] : ''
    },

    getSubjectText() {
      const subject = this.form.subject.trim()
      if (!subject) return ''
      return subject.toLowerCase().startsWith('о ') ? subject : `О ${subject}`
    },

    async readLogoBuffer() {
      if (!this.logoFile) return null

      const buffer = await this.logoFile.arrayBuffer()
      const type = this.getImageType(this.logoFile.type, this.logoFile.name)
      if (!type) {
        alert('Поддерживаются изображения PNG, JPG, GIF и BMP.')
        return null
      }

      return { data: new Uint8Array(buffer), type }
    },

    getImageType(mimeType, fileName) {
      const map = {
        'image/png': 'png',
        'image/jpeg': 'jpg',
        'image/jpg': 'jpg',
        'image/gif': 'gif',
        'image/bmp': 'bmp',
      }
      if (map[mimeType]) return map[mimeType]

      const ext = fileName.split('.').pop()?.toLowerCase()
      if (ext === 'png') return 'png'
      if (ext === 'jpg' || ext === 'jpeg') return 'jpg'
      if (ext === 'gif') return 'gif'
      if (ext === 'bmp') return 'bmp'
      return null
    },

    centeredParagraph(children, spacing = {}) {
      return new Paragraph({
        alignment: AlignmentType.CENTER,
        spacing,
        children,
      })
    },

    leftParagraph(text, options = {}) {
      return new Paragraph({
        alignment: AlignmentType.LEFT,
        spacing: options.spacing,
        children: [
          new TextRun({
            text,
            size: options.size ?? 22,
            font: 'Times New Roman',
          }),
        ],
      })
    },

    borderlessTable(rows) {
      const none = { style: BorderStyle.NONE, size: 0, color: 'FFFFFF' }
      return new Table({
        width: { size: 100, type: WidthType.PERCENTAGE },
        borders: {
          top: none,
          bottom: none,
          left: none,
          right: none,
          insideHorizontal: none,
          insideVertical: none,
        },
        rows,
      })
    },

    async buildDocument() {
      const children = []
      const logo = await this.readLogoBuffer()

      if (logo) {
        children.push(
          this.centeredParagraph([
            new ImageRun({
              type: logo.type,
              data: logo.data,
              transformation: { width: 180, height: 110 },
            }),
          ], { after: 120 }),
        )
      }

      children.push(
        this.centeredParagraph([
          new TextRun({
            text: this.form.companyName,
            bold: true,
            size: 24,
            font: 'Times New Roman',
          }),
        ], { after: 80 }),
        this.centeredParagraph([
          new TextRun({
            text: `Телефон ${this.form.phone}, факс ${this.form.phone}`,
            size: 20,
            font: 'Times New Roman',
          }),
        ], { after: 60 }),
        this.centeredParagraph(
          [
            new TextRun({ text: 'E-mail: ', size: 20, font: 'Times New Roman' }),
            new ExternalHyperlink({
              link: `mailto:${this.form.email}`,
              children: [
                new TextRun({
                  text: this.form.email,
                  size: 20,
                  font: 'Times New Roman',
                  color: '0563C1',
                  underline: {},
                }),
              ],
            }),
          ],
          { after: 60 },
        ),
      )

      const today = this.formatDate(new Date())
      const recipientLines = this.getRecipientLines()
      const recipientParagraphs = recipientLines.map(
        (line) =>
          new Paragraph({
            alignment: AlignmentType.RIGHT,
            children: [new TextRun({ text: line, size: 22, font: 'Times New Roman' })],
          }),
      )

      children.push(
        this.borderlessTable([
          new TableRow({
            children: [
              new TableCell({
                width: { size: 50, type: WidthType.PERCENTAGE },
                children: [
                  this.leftParagraph(`От ${today}`, { spacing: { after: 80 } }),
                ],
              }),
              new TableCell({
                width: { size: 50, type: WidthType.PERCENTAGE },
                children: recipientParagraphs.length
                  ? recipientParagraphs
                  : [new Paragraph({ children: [new TextRun({ text: '' })] })],
              }),
            ],
          }),
        ]),
      )

      children.push(
        this.leftParagraph(this.getSubjectText(), { spacing: { before: 240, after: 200 } }),
        new Paragraph({
          alignment: AlignmentType.CENTER,
          spacing: { after: 200 },
          children: [
            new TextRun({
              text: `Уважаемый ${this.getSalutationName()},`,
              size: 22,
              font: 'Times New Roman',
            }),
          ],
        }),
        this.leftParagraph(this.form.content, { spacing: { after: 400 } }),
        this.borderlessTable([
          new TableRow({
            children: [
              new TableCell({
                width: { size: 50, type: WidthType.PERCENTAGE },
                children: [
                  new Paragraph({
                    children: [
                      new TextRun({
                        text: this.form.senderRole,
                        size: 22,
                        font: 'Times New Roman',
                      }),
                    ],
                  }),
                ],
              }),
              new TableCell({
                width: { size: 50, type: WidthType.PERCENTAGE },
                children: [
                  new Paragraph({
                    alignment: AlignmentType.RIGHT,
                    children: [
                      new TextRun({
                        text: this.form.fio,
                        size: 22,
                        font: 'Times New Roman',
                      }),
                    ],
                  }),
                ],
              }),
            ],
          }),
          new TableRow({
            children: [
              new TableCell({
                width: { size: 50, type: WidthType.PERCENTAGE },
                children: [
                  new Paragraph({
                    spacing: { before: 200 },
                    children: [
                      new TextRun({
                        text: 'Подпись _______________________',
                        size: 22,
                        font: 'Times New Roman',
                      }),
                    ],
                  }),
                ],
              }),
              new TableCell({
                width: { size: 50, type: WidthType.PERCENTAGE },
                children: [new Paragraph({ children: [new TextRun({ text: '' })] })],
              }),
            ],
          }),
        ]),
      )

      return new Document({
        sections: [{ children }],
      })
    },

    async generateDocx() {
      this.generating = true
      try {
        const doc = await this.buildDocument()
        const blob = await Packer.toBlob(doc)
        const mime =
          'application/vnd.openxmlformats-officedocument.wordprocessingml.document'
        const docBlob = blob.slice(0, blob.size, mime)
        saveAs(docBlob, 'письмо.docx')
      } catch (error) {
        console.error(error)
        alert('Не удалось сформировать документ. Проверьте заполнение полей.')
      } finally {
        this.generating = false
      }
    },
  },
}
</script>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: #f4f6f8;
  color: #1a1a1a;
}

.page {
  max-width: 640px;
  margin: 0 auto;
  padding: 2rem 1rem 3rem;
}

h1 {
  font-size: 1.5rem;
  margin-bottom: 1.5rem;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  background: #fff;
  padding: 1.5rem;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

.field {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
  font-size: 0.9rem;
}

.field input,
.field textarea {
  padding: 0.5rem 0.65rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  font: inherit;
}

.logo-preview {
  max-width: 200px;
  max-height: 120px;
  margin-top: 0.5rem;
  object-fit: contain;
}

.btn {
  margin-top: 0.5rem;
  padding: 0.65rem 1rem;
  background: #2563eb;
  color: #fff;
  border: none;
  border-radius: 4px;
  font: inherit;
  cursor: pointer;
}

.btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}
</style>
