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

      <section class="attachments-section">
        <h2>Приложения к письму</h2>
        

        <div
          v-for="(attachment, index) in attachments"
          :key="attachment.id"
          class="attachment-card"
        >
          <div class="attachment-card__header">
            <h3>Приложение {{ index + 1 }}</h3>
            <button
              v-if="attachments.length > 1"
              type="button"
              class="btn-remove"
              @click="removeAttachment(index)"
            >
              Удалить
            </button>
          </div>

          <label class="field">
            <span>Заголовок приложения</span>
            <input
              v-model="attachment.title"
              type="text"
              placeholder="Например, «Причина отмены лабораторной»"
            />
          </label>

          <label class="field">
            <span>Текст приложения</span>
            <textarea
              v-model="attachment.text"
              rows="4"
              placeholder="Произвольный текст без изображений"
            />
          </label>

          <label class="field">
            <span>Количество листов</span>
            <input
              v-model.number="attachment.pages"
              type="number"
              min="1"
              placeholder="Например, 3"
            />
          </label>
        </div>

        <button type="button" class="btn btn-secondary" @click="addAttachment">
          + Добавить приложение
        </button>
      </section>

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
  PageBreak,
  Packer,
  Paragraph,
  Table,
  TableCell,
  TableRow,
  TextRun,
  WidthType,
} from 'docx'
import { saveAs } from 'file-saver'


let attachmentIdCounter = 1

function createAttachment() {
  return {
    id: attachmentIdCounter++,
    title: '',
    text: '',
    pages: null,
  }
}

export default {
  data() {
    return {
      generating: false,
      logoFile: null,
      logoPreview: null,
      attachments: [createAttachment()],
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
    addAttachment() {
      this.attachments.push(createAttachment())
    },

    removeAttachment(index) {
      this.attachments.splice(index, 1)
    },

    getValidAttachments() {
      return this.attachments.filter(
        (item) => item.title.trim() || item.text.trim(),
      )
    },

    getAttachmentLabel(index, total) {
      return total === 1 ? 'Приложение' : `Приложение ${index + 1}`
    },

    formatAttachmentListItem(attachment, index) {
      let line = `${index + 1}. ${attachment.title.trim()}`
      const pages = Number(attachment.pages)
      if (pages > 0) {
        line += ` на ${pages} л.`
      }
      return line
    },

    textToParagraphs(text, options = {}) {
      const lines = text.split('\n').map((line) => line.trim())
      const nonEmpty = lines.filter(Boolean)
      if (!nonEmpty.length) {
        return [new Paragraph({ children: [new TextRun({ text: '' })] })]
      }
      return nonEmpty.map(
        (line) =>
          new Paragraph({
            alignment: options.alignment ?? AlignmentType.LEFT,
            spacing: options.spacing,
            children: [
              new TextRun({
                text: line,
                size: options.size ?? 22,
                font: 'Times New Roman',
                bold: options.bold,
              }),
            ],
          }),
      )
    },

    buildAttachmentListParagraphs() {
      const valid = this.getValidAttachments()
      if (!valid.length) return []

      const paragraphs = [
        this.leftParagraph('Приложение:', { spacing: { before: 120, after: 80 } }),
      ]

      valid.forEach((attachment, index) => {
        paragraphs.push(
          this.leftParagraph(this.formatAttachmentListItem(attachment, index), {
            spacing: { after: 60 },
          }),
        )
      })

      return paragraphs
    },

    buildAttachmentSections() {
      const valid = this.getValidAttachments()
      if (!valid.length) return []

      const sections = []
      const total = valid.length

      valid.forEach((attachment, index) => {
        const title = attachment.title.trim()
        const text = attachment.text.trim()
        const block = [
          new Paragraph({ children: [new PageBreak()] }),
          this.rightParagraph(this.getAttachmentLabel(index, total), { after: 200 }),
        ]

        if (title) {
          block.push(
            ...this.textToParagraphs(title, {
              alignment: AlignmentType.CENTER,
              bold: true,
              spacing: { after: 200 },
            }),
          )
        }

        if (text) {
          block.push(
            ...this.textToParagraphs(text, {
              spacing: { after: 120 },
            }),
          )
        }

        sections.push(...block)
      })

      return sections
    },

    rightParagraph(text, spacing = {}) {
      return new Paragraph({
        alignment: AlignmentType.RIGHT,
        spacing,
        children: [
          new TextRun({
            text,
            size: 22,
            font: 'Times New Roman',
          }),
        ],
      })
    },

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
            text: `Телефон ${this.form.phone}`,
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
        this.leftParagraph(this.form.content, { spacing: { after: 200 } }),
        ...this.buildAttachmentListParagraphs(),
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
        ...this.buildAttachmentSections(),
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

.btn-secondary {
  background: #e5e7eb;
  color: #1a1a1a;
}

.btn-secondary:hover {
  background: #d1d5db;
}

.attachments-section {
  margin-top: 0.5rem;
  padding-top: 1rem;
  border-top: 1px solid #e5e7eb;
}

.attachments-section h2 {
  font-size: 1.1rem;
  margin: 0 0 0.5rem;
}

.hint {
  margin: 0 0 1rem;
  font-size: 0.85rem;
  color: #555;
}

.attachment-card {
  padding: 1rem;
  margin-bottom: 1rem;
  background: #f9fafb;
  border: 1px solid #e5e7eb;
  border-radius: 6px;
}

.attachment-card__header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.75rem;
}

.attachment-card__header h3 {
  margin: 0;
  font-size: 1rem;
}

.btn-remove {
  padding: 0.35rem 0.65rem;
  border: 1px solid #dc2626;
  border-radius: 4px;
  background: #fff;
  color: #dc2626;
  font: inherit;
  cursor: pointer;
}

.btn-remove:hover {
  background: #fef2f2;
}
</style>
