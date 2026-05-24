<template>
  <div class="page">
    <header class="page-header">
      <h1>Генератор официального письма</h1>
      <p class="page-header__subtitle">
        Заполните разделы слева — справа отображается предпросмотр письма в реальном времени.
      </p>
    </header>

    <div class="layout">
      <form class="editor" @submit.prevent="generateDocx" novalidate>
        <div v-if="showValidationSummary" class="alert" role="alert">
          <strong>Исправьте ошибки перед генерацией:</strong>
          <ul>
            <li v-for="(message, key) in validationErrors" :key="key">{{ message }}</li>
          </ul>
        </div>

        <fieldset class="section section--org">
          <legend class="section__title">
            <span class="section__badge">1</span>
            Организация (шапка письма)
          </legend>
          <p class="section__hint">Логотип, название компании и контакты в верхней части документа.</p>

          <label class="field" :class="fieldClass('logo')">
            <span>Логотип</span>
            <input type="file" accept="image/*" @change="onLogoChange" />
            <img v-if="logoPreview" :src="logoPreview" alt="Превью логотипа" class="logo-preview" />
          </label>

          <label class="field" :class="fieldClass('companyName')">
            <span>Название компании <em class="req">*</em></span>
            <input
              v-model="form.companyName"
              type="text"
              placeholder="Например, «Акционерное общество «XXXXXXXXX»»"
              @blur="touchField('companyName')"
            />
            <span v-if="fieldError('companyName')" class="field-error">{{ fieldError('companyName') }}</span>
          </label>

          <div class="field-row">
            <label class="field" :class="fieldClass('phone')">
              <span>Телефон <em class="req">*</em></span>
              <input
                v-model="form.phone"
                type="text"
                placeholder="Например, +7 (495) 123-44-55"
                @blur="touchField('phone')"
              />
              <span v-if="fieldError('phone')" class="field-error">{{ fieldError('phone') }}</span>
            </label>

            <label class="field" :class="fieldClass('email')">
              <span>Email <em class="req">*</em></span>
              <input
                v-model="form.email"
                type="email"
                placeholder="Например, info@example.ru"
                @blur="touchField('email')"
              />
              <span v-if="fieldError('email')" class="field-error">{{ fieldError('email') }}</span>
            </label>
          </div>
        </fieldset>

        <fieldset class="section section--recipient">
          <legend class="section__title">
            <span class="section__badge">2</span>
            Получатель
          </legend>
          <p class="section__hint">Каждая строка — отдельная строка в правом блоке адресата (должность, организация, ФИО).</p>

          <label class="field" :class="fieldClass('recipient')">
            <span>Кому отправляется <em class="req">*</em></span>
            <textarea
              v-model="form.recipient"
              rows="3"
              placeholder="Старосте&#10;ООО &quot;Станкин&quot;&#10;Петрову Петру Викторовичу"
              @blur="touchField('recipient')"
            />
            <span v-if="fieldError('recipient')" class="field-error">{{ fieldError('recipient') }}</span>
          </label>
        </fieldset>

        <fieldset class="section section--body">
          <legend class="section__title">
            <span class="section__badge">3</span>
            Текст письма
          </legend>
          <p class="section__hint">Тема, обращение, основной текст и перечень приложений в теле письма.</p>

          <label class="field" :class="fieldClass('subject')">
            <span>Тема письма <em class="req">*</em></span>
            <input
              v-model="form.subject"
              type="text"
              placeholder="Например, «Лабораторная работа»"
              @blur="touchField('subject')"
            />
            <span v-if="fieldError('subject')" class="field-error">{{ fieldError('subject') }}</span>
          </label>

          <label class="field" :class="fieldClass('content')">
            <span>Содержание письма <em class="req">*</em></span>
            <textarea
              v-model="form.content"
              rows="4"
              placeholder="Например, «Хочу сдать лабораторные на пятёрку»"
              @blur="touchField('content')"
            />
            <span v-if="fieldError('content')" class="field-error">{{ fieldError('content') }}</span>
          </label>
        </fieldset>

        <fieldset class="section section--sender">
          <legend class="section__title">
            <span class="section__badge">4</span>
            Отправитель (подпись)
          </legend>
          <p class="section__hint">Должность и ФИО в нижней части письма.</p>

          <div class="field-row">
            <label class="field" :class="fieldClass('senderRole')">
              <span>Должность <em class="req">*</em></span>
              <input
                v-model="form.senderRole"
                type="text"
                placeholder="Например, «Студент»"
                @blur="touchField('senderRole')"
              />
              <span v-if="fieldError('senderRole')" class="field-error">{{ fieldError('senderRole') }}</span>
            </label>

            <label class="field" :class="fieldClass('fio')">
              <span>ФИО отправителя <em class="req">*</em></span>
              <input
                v-model="form.fio"
                type="text"
                placeholder="Например, «Иванов Иван Иванович»"
                @blur="touchField('fio')"
              />
              <span v-if="fieldError('fio')" class="field-error">{{ fieldError('fio') }}</span>
            </label>
          </div>
        </fieldset>

        <fieldset class="section section--attachments">
          <legend class="section__title">
            <span class="section__badge">5</span>
            Приложения
          </legend>
          <p class="section__hint">
            Необязательно.
          </p>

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
              <span>Заголовок</span>
              <input v-model="attachment.title" type="text" placeholder="Например, «Причина отмены лабораторной»" />
            </label>

            <label class="field">
              <span>Текст</span>
              <textarea v-model="attachment.text" rows="3" placeholder="Текст без изображений" />
            </label>

            <label class="field field--compact">
              <span>Количество листов</span>
              <input v-model.number="attachment.pages" type="number" min="1" placeholder="Например, 3" />
            </label>
          </div>

          <button type="button" class="btn btn-secondary" @click="addAttachment">
            + Добавить приложение
          </button>
        </fieldset>

        <div class="form-actions">
          <button type="submit" class="btn btn-primary" :disabled="generating">
            {{ generating ? 'Генерация…' : 'Сгенерировать DOCX' }}
          </button>
        </div>
      </form>

      <aside class="preview-panel" aria-label="Предпросмотр письма">
        <h2 class="preview-panel__title">Предпросмотр</h2>
        <div class="preview-doc">
          <div v-if="logoPreview" class="preview-doc__logo-wrap">
            <img :src="logoPreview" alt="" class="preview-doc__logo" />
          </div>
          <p v-else class="preview-placeholder preview-doc__logo-placeholder">Логотип не загружен</p>

          <p class="preview-doc__company">{{ previewCompanyName }}</p>
          <p class="preview-doc__contacts">Телефон {{ previewPhone }}</p>
          <p class="preview-doc__contacts">
            E-mail:
            <a v-if="form.email.trim()" :href="'mailto:' + form.email.trim()">{{ form.email }}</a>
            <span v-else class="preview-placeholder">—</span>
          </p>

          <div class="preview-doc__meta">
            <div class="preview-doc__meta-left">От {{ previewDate }}</div>
            <div class="preview-doc__meta-right">
              <p v-for="(line, i) in previewRecipientLines" :key="i">{{ line }}</p>
              <p v-if="!previewRecipientLines.length" class="preview-placeholder">Адресат не указан</p>
            </div>
          </div>

          <p class="preview-doc__subject">{{ previewSubject }}</p>
          <p class="preview-doc__salutation">{{ previewSalutation }}</p>
          <p class="preview-doc__content">{{ previewContent }}</p>

          <div v-if="previewAttachmentList.length" class="preview-doc__attach-list">
            <p><strong>Приложение:</strong></p>
            <ol>
              <li v-for="(item, i) in previewAttachmentList" :key="i">{{ item }}</li>
            </ol>
          </div>

          <div class="preview-doc__signature">
            <span>{{ previewSenderRole }}</span>
            <span>{{ previewFio }}</span>
          </div>
          <p class="preview-doc__sign-line">Подпись _______________________</p>

          <template v-if="previewAttachmentPages.length">
            <div
              v-for="page in previewAttachmentPages"
              :key="page.id"
              class="preview-doc__attachment-page"
            >
              <hr class="preview-doc__page-break" />
              <p class="preview-doc__attach-label">{{ page.label }}</p>
              <p v-if="page.title" class="preview-doc__attach-title">{{ page.title }}</p>
              <p v-for="(line, j) in page.textLines" :key="j" class="preview-doc__attach-text">{{ line }}</p>
            </div>
          </template>
        </div>
      </aside>
    </div>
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

const EMAIL_RE = /^[^\s@]+@[^\s@]+\.[^\s@]+$/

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
      submitted: false,
      touched: {},
      validationErrors: {},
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
  computed: {
    showValidationSummary() {
      return this.submitted && Object.keys(this.validationErrors).length > 0
    },
    previewDate() {
      return this.formatDate(new Date())
    },
    previewCompanyName() {
      return this.form.companyName.trim() || 'Название компании'
    },
    previewPhone() {
      return this.form.phone.trim() || '—'
    },
    previewSubject() {
      const text = this.getSubjectText()
      return text || 'О …'
    },
    previewContent() {
      return this.form.content.trim() || 'Текст письма…'
    },
    previewSalutation() {
      const name = this.getSalutationName()
      return name ? `Уважаемый ${name},` : 'Уважаемый …,'
    },
    previewRecipientLines() {
      return this.getRecipientLines()
    },
    previewSenderRole() {
      return this.form.senderRole.trim() || 'Должность'
    },
    previewFio() {
      return this.form.fio.trim() || 'ФИО отправителя'
    },
    previewAttachmentList() {
      return this.getValidAttachments().map((att, index) =>
        this.formatAttachmentListItem(att, index),
      )
    },
    previewAttachmentPages() {
      const valid = this.getValidAttachments()
      const total = valid.length
      return valid.map((att, index) => ({
        id: att.id,
        label: this.getAttachmentLabel(index, total),
        title: att.title.trim(),
        textLines: att.text
          .split('\n')
          .map((l) => l.trim())
          .filter(Boolean),
      }))
    },
  },
  methods: {
    touchField(name) {
      this.touched[name] = true
      this.validationErrors = this.validateForm()
    },

    fieldClass(name) {
      return { 'field--error': !!this.fieldError(name) }
    },

    fieldError(name) {
      if (!this.submitted && !this.touched[name]) return ''
      return this.validationErrors[name] || ''
    },

    validateForm() {
      const errors = {}

      if (!this.form.companyName.trim()) {
        errors.companyName = 'Укажите название компании'
      }
      if (!this.form.phone.trim()) {
        errors.phone = 'Укажите телефон'
      }
      if (!this.form.email.trim()) {
        errors.email = 'Укажите email'
      } else if (!EMAIL_RE.test(this.form.email.trim())) {
        errors.email = 'Некорректный формат email'
      }
      if (!this.form.recipient.trim()) {
        errors.recipient = 'Укажите получателя (хотя бы одну строку)'
      }
      if (!this.form.subject.trim()) {
        errors.subject = 'Заполните тему письма'
      }
      if (!this.form.content.trim()) {
        errors.content = 'Заполните содержание письма'
      }
      if (!this.form.senderRole.trim()) {
        errors.senderRole = 'Укажите должность отправителя'
      }
      if (!this.form.fio.trim()) {
        errors.fio = 'Укажите ФИО отправителя'
      }

      return errors
    },

    scrollToFirstError() {
      this.$nextTick(() => {
        const el = document.querySelector('.field--error')
        el?.scrollIntoView({ behavior: 'smooth', block: 'center' })
      })
    },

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
      let line = `${index + 1}. ${attachment.title.trim() || 'Без названия'}`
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

    centeredTextParagraph(text, spacing = {}) {
      return new Paragraph({
        alignment: AlignmentType.CENTER,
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
        this.centeredTextParagraph(this.getSubjectText(), {
          before: 240,
          after: 200,
        }),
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
      this.submitted = true
      this.validationErrors = this.validateForm()

      if (Object.keys(this.validationErrors).length) {
        this.scrollToFirstError()
        return
      }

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
  background: #eef1f5;
  color: #1a1a1a;
}

.page {
  max-width: 1280px;
  margin: 0 auto;
  padding: 1.5rem 1rem 2.5rem;
}

.page-header {
  margin-bottom: 1.25rem;
}

.page-header h1 {
  font-size: 1.5rem;
  margin: 0 0 0.35rem;
}

.page-header__subtitle {
  margin: 0;
  color: #555;
  font-size: 0.95rem;
}

.layout {
  display: grid;
  grid-template-columns: minmax(320px, 1fr) minmax(300px, 420px);
  gap: 1.25rem;
  align-items: start;
}

.editor {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.section {
  margin: 0;
  padding: 1.25rem;
  border: 1px solid #e2e8f0;
  border-radius: 10px;
  background: #fff;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
}

.section--org {
  border-top: 3px solid #3b82f6;
}

.section--recipient {
  border-top: 3px solid #8b5cf6;
}

.section--body {
  border-top: 3px solid #10b981;
}

.section--sender {
  border-top: 3px solid #f59e0b;
}

.section--attachments {
  border-top: 3px solid #64748b;
}

.section__title {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 1.05rem;
  font-weight: 600;
  padding: 0 0.25rem;
  margin-bottom: 0.25rem;
}

.section__badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 1.5rem;
  height: 1.5rem;
  border-radius: 50%;
  background: #1e293b;
  color: #fff;
  font-size: 0.75rem;
  font-weight: 700;
}

.section__hint {
  margin: 0 0 1rem;
  font-size: 0.85rem;
  color: #64748b;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
  font-size: 0.9rem;
  margin-bottom: 0.85rem;
}

.field--compact {
  max-width: 140px;
}

.field-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.75rem;
}

.field-row .field {
  margin-bottom: 0;
}

.field input,
.field textarea {
  padding: 0.5rem 0.65rem;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  font: inherit;
  transition: border-color 0.15s, box-shadow 0.15s;
}

.field input:focus,
.field textarea:focus {
  outline: none;
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.15);
}

.field--error input,
.field--error textarea {
  border-color: #dc2626;
  background: #fef2f2;
}

.field-error {
  font-size: 0.8rem;
  color: #dc2626;
}

.req {
  color: #dc2626;
  font-style: normal;
}

.alert {
  padding: 0.85rem 1rem;
  background: #fef2f2;
  border: 1px solid #fecaca;
  border-radius: 8px;
  color: #991b1b;
  font-size: 0.9rem;
}

.alert ul {
  margin: 0.5rem 0 0;
  padding-left: 1.25rem;
}

.logo-preview {
  max-width: 160px;
  max-height: 100px;
  margin-top: 0.35rem;
  object-fit: contain;
}

.form-actions {
  position: sticky;
  bottom: 0.75rem;
  padding: 0.75rem 0;
}

.btn {
  padding: 0.65rem 1rem;
  border: none;
  border-radius: 6px;
  font: inherit;
  cursor: pointer;
}

.btn-primary {
  width: 100%;
  background: #2563eb;
  color: #fff;
  font-weight: 600;
}

.btn-primary:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-primary:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.btn-secondary {
  background: #e2e8f0;
  color: #1e293b;
}

.btn-secondary:hover {
  background: #cbd5e1;
}

.attachment-card {
  padding: 1rem;
  margin-bottom: 0.85rem;
  background: #f8fafc;
  border: 1px dashed #cbd5e1;
  border-radius: 8px;
}

.attachment-card__header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.5rem;
}

.attachment-card__header h3 {
  margin: 0;
  font-size: 0.95rem;
}

.btn-remove {
  padding: 0.3rem 0.6rem;
  border: 1px solid #dc2626;
  border-radius: 4px;
  background: #fff;
  color: #dc2626;
  font: inherit;
  font-size: 0.85rem;
  cursor: pointer;
}

.btn-remove:hover {
  background: #fef2f2;
}

/* Preview panel */
.preview-panel {
  position: sticky;
  top: 1rem;
  background: #fff;
  border: 1px solid #e2e8f0;
  border-radius: 10px;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.08);
  overflow: hidden;
}

.preview-panel__title {
  margin: 0;
  padding: 0.75rem 1rem;
  font-size: 0.95rem;
  font-weight: 600;
  background: #1e293b;
  color: #fff;
}

.preview-doc {
  padding: 1.25rem 1rem 1.5rem;
  font-family: 'Times New Roman', Times, serif;
  font-size: 0.8rem;
  line-height: 1.45;
  color: #111;
  max-height: calc(100vh - 5rem);
  overflow-y: auto;
}

.preview-doc__logo-wrap {
  text-align: center;
  margin-bottom: 0.5rem;
}

.preview-doc__logo {
  max-width: 140px;
  max-height: 85px;
  object-fit: contain;
}

.preview-doc__logo-placeholder {
  text-align: center;
  font-size: 0.75rem;
  margin-bottom: 0.5rem;
}

.preview-doc__company {
  text-align: center;
  font-weight: bold;
  margin: 0 0 0.25rem;
}

.preview-doc__contacts {
  text-align: center;
  margin: 0 0 0.15rem;
  font-size: 0.72rem;
}

.preview-doc__contacts a {
  color: #0563c1;
}

.preview-doc__meta {
  display: flex;
  justify-content: space-between;
  gap: 1rem;
  margin-top: 1rem;
  font-size: 0.78rem;
}

.preview-doc__meta-right {
  text-align: right;
}

.preview-doc__meta-right p {
  margin: 0 0 0.15rem;
}

.preview-doc__subject {
  text-align: center;
  font-weight: normal;
  margin: 1rem 0 0.75rem;
}

.preview-doc__salutation {
  text-align: center;
  margin: 0 0 0.75rem;
}

.preview-doc__content {
  text-align: left;
  margin: 0 0 0.75rem;
  white-space: pre-wrap;
}

.preview-doc__attach-list {
  margin: 0.5rem 0 0.75rem;
  font-size: 0.78rem;
}

.preview-doc__attach-list ol {
  margin: 0.25rem 0 0;
  padding-left: 1.25rem;
}

.preview-doc__signature {
  display: flex;
  justify-content: space-between;
  margin-top: 0.75rem;
  font-size: 0.78rem;
}

.preview-doc__sign-line {
  margin: 0.35rem 0 0;
  font-size: 0.78rem;
}

.preview-doc__page-break {
  border: none;
  border-top: 1px dashed #94a3b8;
  margin: 1rem 0 0.75rem;
}

.preview-doc__attach-label {
  text-align: right;
  font-weight: normal;
  margin: 0 0 0.5rem;
}

.preview-doc__attach-title {
  text-align: center;
  font-weight: bold;
  margin: 0 0 0.5rem;
}

.preview-doc__attach-text {
  margin: 0 0 0.25rem;
  white-space: pre-wrap;
}

.preview-placeholder {
  color: #94a3b8;
  font-style: italic;
}

@media (max-width: 900px) {
  .layout {
    grid-template-columns: 1fr;
  }

  .preview-panel {
    position: static;
  }

  .field-row {
    grid-template-columns: 1fr;
  }

  .form-actions {
    position: static;
  }
}
</style>
