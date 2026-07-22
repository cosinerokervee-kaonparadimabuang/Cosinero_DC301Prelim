<script setup>
import Book from './components/Book.vue'
</script>

<template>
  <Book
    bookName="Harry Potter and the Sorcerer's Stone"
    author="J.K. Rowling"
    :isSold="false"
  />

  <Book
    bookName="Harry Potter and the Goblet of Fire"
    author="J.K. Rowling"
    :isSold="true"
  />

  <Book
    bookName="Harry Potter and the Deathly Hallows"
    author="J.K. Rowling"
    :isSold="true"
  />
</template>