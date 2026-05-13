<template>
  <div>

    <h2>School Timetable</h2>

    <table border="1">

      <tr>
        <th>Time</th>
        <th>Monday</th>
        <th>Tuesday</th>
        <th>Wednesday</th>
        <th>Thursday</th>
        <th>Friday</th>
      </tr>

      <tr>
        <td>8:00 - 8:40</td>
        <td @click="show('DJF')">DJF</td>
        <td @click="show('GR')">GR</td>
        <td @click="show('UI/UX')">UI/UX</td>
        <td @click="show('DW')">DW</td>
        <td @click="show('VC')">VC</td>
      </tr>

      <tr>
        <td>8:40 - 9:20</td>
        <td @click="show('ENG')">ENG</td>
        <td @click="show('KINY')">KINY</td>
        <td @click="show('CL')">CL</td>
        <td @click="show('DJF')">DJF</td>
        <td @click="show('GR')">GR</td>
      </tr>

      <tr>
        <td>9:20 - 10:00</td>
        <td @click="show('DW')">DW</td>
        <td @click="show('VC')">VC</td>
        <td @click="show('ENG')">ENG</td>
        <td @click="show('KINY')">KINY</td>
        <td @click="show('UI/UX')">UI/UX</td>
      </tr>

      <tr>
        <td>10:00 - 10:40</td>
        <td @click="show('CL')">CL</td>
        <td @click="show('DJF')">DJF</td>
        <td @click="show('GR')">GR</td>
        <td @click="show('DW')">DW</td>
        <td @click="show('VC')">VC</td>
      </tr>

      <tr>
        <td>10:40 - 11:20</td>
        <td @click="show('UI/UX')">UI/UX</td>
        <td @click="show('ENG')">ENG</td>
        <td @click="show('KINY')">KINY</td>
        <td @click="show('CL')">CL</td>
        <td @click="show('DJF')">DJF</td>
      </tr>

    </table>

    <h3>{{ subject }}</h3>
    <p>{{ message }}</p>

  </div>
</template>

<script>
export default {

  data() {
    return {
      subject: '',
      message: ''
    }
  },

  methods: {

    show(sub) {

      this.subject = sub

      if (sub == 'DJF') {
        this.message =
        'Develop JavaScript Fundamental teaches variables, functions and events.'
      }

      else if (sub == 'GR') {
        this.message =
        'Graphic Design teaches logos, posters and visual creativity.'
      }

      else if (sub == 'UI/UX') {
        this.message =
        'UI/UX teaches designing websites and applications.'
      }

      else if (sub == 'DW') {
        this.message =
        'Develop Website teaches HTML, CSS and Vue.'
      }

      else if (sub == 'VC') {
        this.message =
        'Version Control teaches Git and GitHub.'
      }

      else if (sub == 'KINY') {
        this.message =
        'Kinyarwanda improves speaking and writing skills.'
      }

      else if (sub == 'ENG') {
        this.message =
        'English improves grammar and communication.'
      }

      else if (sub == 'CL') {
        this.message =
        'Computer Literacy teaches basic computer skills.'
      }

    }

  }

}
</script>
<style>

body{
  background-color: #f2f2f2;
  font-family: Arial;
}

h2{
  color: darkblue;
  text-align: center;
}

table{
  width: 90%;
  text-align: center;
  border-collapse: collapse;
  margin: auto;
  background-color: white;
}

th{
  background-color: #4CAF50;
  color: white;
}

td,th{
  padding: 10px;
  border: 1px solid gray;
}

td{
  cursor: pointer;
}

td:hover{
  background-color: lightblue;
}

p{
  width: 60%;
  margin: auto;
  margin-top: 20px;
  background-color: white;
  padding: 15px;
  border-radius: 5px;
}

h3{
  text-align: center;
  color: darkred;
}

</style>