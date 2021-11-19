Records are stored in a MongoDB NoSQL instance. This instance holds two collections for the recently submitted data and older, archived data respectively. They both share the same property structure but are kept in separate collections so they may be divided and displayed separately on the UI. 

Below are snippets of the models showing these two record types and properties (these may also be accessed [here](https://github.com/JulianSegunderaBass/distancing-analytics-dashboard/tree/master/models)). Note that the unique ID property is generated in MongoDB and isn't included in these models.

```javascript
const RecentDataSchema = new mongoose.Schema({
    recordDate: {
        type: Date,
        required: true
    },
    violationCount: {
        type: Number,
        required: true
    },
    headcount: {
        type: Number,
        required: true
    },
    recordLocation: {
        type: String,
        required: true
    }
});

const OldDataSchema = new mongoose.Schema({
    recordDate: {
        type: Date,
        required: true
    },
    violationCount: {
        type: Number,
        required: true
    },
    headcount: {
        type: Number,
        required: true
    },
    recordLocation: {
        type: String,
        required: true
    }
});
```
In the event users try to interact with data not following these Mongoose schemas, an error message is displayed on the UI.